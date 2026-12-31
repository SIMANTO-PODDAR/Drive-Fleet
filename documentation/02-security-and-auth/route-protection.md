# Route Protection

This document details the route protection mechanisms implemented across the **DriveFleet** application, covering frontend edge guards, component-level session verification, backend route middleware attachment, and token transmission patterns.

---

## 1. Frontend Route Guard Implementation (`src/proxy.js`)

Frontend navigation protection is defined in `src/proxy.js`:

```javascript
import { NextResponse } from 'next/server';
import { auth } from './lib/auth';
import { headers } from 'next/headers';

export async function proxy(request) {
    const session = await auth.api.getSession({
        headers: await headers()
    });
    if (session) {
        return NextResponse.next();
    };
    return NextResponse.redirect(new URL('/login', request.url));
};

export const config = {
    matcher: ['/my-bookings', '/my-added-cars', '/add-car']
};
```

### Route Guard Behavior and Scope

- **Protected Path Matchers:** The configuration matches three sensitive user routes:
  - `/my-bookings`
  - `/my-added-cars`
  - `/add-car`
- **Session Evaluation:** The function calls `auth.api.getSession({ headers: await headers() })` on the server before rendering the matched route.
- **Redirection Logic:**
  - If a valid session is resolved: Returns `NextResponse.next()`, allowing the request to proceed to the page component.
  - If no session is detected: Halts request processing and returns `NextResponse.redirect(new URL('/login', request.url))`.

> **Implementation Note on Runtime Activation:**  
> In standard Next.js conventions, middleware is typically configured within a file named `middleware.js` or `middleware.ts` located at the project root or inside `src/`. In this repository, the guard function is defined in `src/proxy.js`. Static source-code inspection alone cannot establish whether Next.js runtime bindings or custom build wrappers activate `proxy.js` as an edge middleware without runtime execution.

---

## 2. Component-Level Route Protection

In addition to edge proxy rules, individual page components and interactive widgets implement defense-in-depth session checks:

### 1. Server Components (`my-added-cars` and `my-bookings`)

Both `src/app/(pages)/my-added-cars/page.jsx` and `src/app/(pages)/my-bookings/page.jsx` read the user session and token directly on the server during rendering:

```javascript
const session = await auth.api.getSession({ headers: await headers() });
const token = await auth.api.getToken({ headers: await headers() });
const userId = session?.user?.id;
const userToken = token?.token;
```

If the user is unauthenticated, `userId` evaluates to `undefined`, and subsequent backend calls fail or return empty datasets.

### 2. Client Page Component (`add-car`)

In `src/app/(pages)/add-car/page.jsx`, the client hook `authClient.useSession()` monitors session state. On submission, the form retrieves the authenticated user's ID (`user?.id`) and calls `authClient.token()` to attach the required JWT before dispatching the request.

### 3. Interactive Component (`BookNowButton.jsx`)

In `src/Components/BookNowButton.jsx`, client-side validation executes when the user initiates a booking:

```javascript
if (!user) {
    toast.error("Please login and try again.", { id: LoadingToast });
    return;
}
```

If unauthenticated, the modal aborts the submission without issuing a network request.

---

## 3. Backend Route Protection Matrix

The Express backend (`server-a9/`) applies `authMiddleware` (`src/middleware/auth.js`) on selected routes in `src/routes/carsRoutes.js` and `src/routes/bookingsRoutes.js`.

The table below catalogs every backend route and its verified authentication attachment:

| HTTP Method | Endpoint Path | Protected by `authMiddleware` | Token Expected in Header | Frontend Token Acquisition Source |
| --- | --- | --- | --- | --- |
| `GET` | `/` | **No** | None | Public |
| `GET` | `/all-cars` | **No** | None | Public |
| `POST` | `/all-cars` | **Yes** | `Bearer <token>` | `authClient.token()` (Client) |
| `GET` | `/available-cars` | **No** | None | Public |
| `GET` | `/all-cars/:id` | **No** | None | Public |
| `GET` | `/added-cars/:userId` | **Yes** | `Bearer <token>` | `auth.api.getToken()` (Server RSC) |
| `DELETE` | `/all-cars/:id` | **No** | None | Direct fetch call |
| `PATCH` | `/all-cars/:carId` | **No** | None | Direct fetch call |
| `POST` | `/all-bookings` | **No** | None | Direct fetch call with `userId` in body |
| `GET` | `/all-bookings/:userId` | **Yes** | `Bearer <token>` | `auth.api.getToken()` (Server RSC) |

---

## 4. Token Transmission Patterns

When communicating with protected backend routes, the frontend transmits authorization tokens via the standard HTTP `Authorization` header:

```http
Authorization: Bearer <jwt_access_token>
```

### Pattern A: Client Component REST Dispatch

Used in `src/app/(pages)/add-car/page.jsx`:

```javascript
const { data: tokenData } = await authClient.token();
const userToken = tokenData?.token;

const res = await fetch(`${process.env.NEXT_PUBLIC_SERVER_URL}/all-cars`, {
    method: 'POST',
    headers: {
        'content-type': 'application/json',
        authorization: `Bearer ${userToken}`
    },
    body: JSON.stringify(carData)
});
```

### Pattern B: Server Component REST Dispatch

Used in `src/app/(pages)/my-added-cars/page.jsx` and `src/app/(pages)/my-bookings/page.jsx`:

```javascript
const token = await auth.api.getToken({ headers: await headers() });
const userToken = token?.token;

const res = await fetch(`${process.env.NEXT_PUBLIC_SERVER_URL}/added-cars/${userId}`, {
    headers: {
        authorization: `Bearer ${userToken}`,
    },
});
```

For complete technical specifications of all endpoints, see [API Reference](../03-api-and-contracts/api-reference.md).
