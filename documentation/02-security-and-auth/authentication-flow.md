# Authentication Flow

This document details the authentication and identity verification architecture implemented across the **DriveFleet** frontend and backend systems, including the **Better Auth v1** configuration, session handling, JSON Web Token (JWT) issuance, Google OAuth integration, and remote JWKS token verification.

---

## 1. Authentication Architecture Overview

DriveFleet utilizes a decoupled authentication architecture powered by **Better Auth v1**:

- **Authentication Authority:** The Next.js frontend (`Drive-Fleet/`) acts as the identity provider, hosting the Better Auth engine, database adapter, and public key infrastructure.
- **Consumer Service:** The Express backend (`server-a9/`) operates as a resource server, verifying client-provided JWT access tokens cryptographically without direct database access to user credentials.

```mermaid
sequenceDiagram
    autonumber
    actor User as User Browser
    participant ClientAuth as auth-client.js (React)
    participant AuthRoute as Next.js /api/auth/[...all]
    participant AuthDB as MongoDB (drive-fleet-auth)
    participant Backend as Express API (server-a9)

    %% Registration Flow
    rect rgb(240, 248, 255)
    Note over User,AuthDB: User Registration
    User->>ClientAuth: signUp.email({ name, email, password, image })
    ClientAuth->>AuthRoute: POST /api/auth/sign-up/email
    AuthRoute->>AuthDB: insert into user collection
    AuthRoute-->>ClientAuth: 200 OK (Registration success)
    ClientAuth->>ClientAuth: signOut() [Forces explicit login]
    ClientAuth-->>User: Redirect to /login
    end

    %% Login Flow
    rect rgb(255, 250, 240)
    Note over User,AuthDB: User Login & Session Establishment
    User->>ClientAuth: signIn.email({ email, password, callbackURL: "/" })
    ClientAuth->>AuthRoute: POST /api/auth/sign-in/email
    AuthRoute->>AuthDB: Verify credentials against user collection
    AuthRoute-->>ClientAuth: Set-Cookie: better-auth.session_token
    ClientAuth-->>User: Redirect to "/" & toast success
    end

    %% Protected API Call Flow
    rect rgb(245, 255, 245)
    Note over User,Backend: Protected API Request (Bearer JWT)
    User->>ClientAuth: authClient.token()
    ClientAuth->>AuthRoute: GET /api/auth/token
    AuthRoute-->>ClientAuth: { token: "<jwt_access_token>" }
    User->>Backend: POST /all-cars (Headers: { authorization: "Bearer <token>" })
    Backend->>AuthRoute: GET /api/auth/jwks (Fetch public keys)
    AuthRoute-->>Backend: 200 OK (JWKS JSON)
    Backend->>Backend: jwtVerify(token, JWKS)
    Backend-->>User: 200 OK (Car listing created)
    end
```

---

## 2. Server-Side Better Auth Configuration (`src/lib/auth.js`)

The core authentication engine is configured in `src/lib/auth.js`:

```javascript
import { betterAuth } from "better-auth";
import { MongoClient } from "mongodb";
import { mongodbAdapter } from "better-auth/adapters/mongodb";
import { jwt } from "better-auth/plugins";

const client = new MongoClient(process.env.MONGODB_URI);
const db = client.db('drive-fleet-auth');

export const auth = betterAuth({
    database: mongodbAdapter(db, {
        client
    }),

    emailAndPassword: {
        enabled: true,
    },

    socialProviders: {
        google: {
            clientId: process.env.GOOGLE_CLIENT_ID,
            clientSecret: process.env.GOOGLE_CLIENT_SECRET,
        },
    },

    session: {
        cookieCache: true,
        strategy: "jwt",
        maxAge: 5 * 24 * 60 * 60 // 5 days (432,000 seconds)
    },

    plugins: [
        jwt()
    ]
});
```

### Verified Configuration Attributes

| Attribute | Verified Value | Implementation Detail |
| --- | --- | --- |
| **Database Adapter** | `mongodbAdapter` | Connects directly to the dedicated `drive-fleet-auth` database. |
| **Email & Password** | `enabled: true` | Enables email and password registration and login endpoints. |
| **Social Provider** | Google | Configured using `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET`. |
| **Session Strategy** | `"jwt"` | Stateless JWT session strategy; token state is carried via cookies. |
| **Cookie Cache** | `true` | Caches session information in the browser cookie to minimize database round-trips. |
| **Session Max Age** | 432,000 seconds (5 days) | Session validity window; cookies expire after 5 days of inactivity. |
| **JWT Plugin** | `jwt()` | Extends Better Auth with access token generation and a public `/api/auth/jwks` endpoint. |

---

## 3. Client-Side Authentication Configuration (`src/lib/auth-client.js`)

The frontend application exposes client instances via `src/lib/auth-client.js`:

```javascript
import { jwtClient } from "better-auth/client/plugins";
import { createAuthClient } from "better-auth/react";

export const authClient = createAuthClient({
    baseURL: process.env.BETTER_AUTH_URL,
    plugins: [
        jwtClient()
    ]
});

export const { signIn, signUp, useSession } = createAuthClient();
```

### Dual Client Export Strategy

1. **`authClient` (with `jwtClient()`):** Configured with the JWT client plugin. Exposes `authClient.token()`, which invokes `GET /api/auth/token` to retrieve a signed JWT access token. This client is used whenever client components make authenticated REST API calls to the Express backend (e.g. `AddCarPage.jsx`).
2. **`{ signIn, signUp, useSession }`:** Standard React client exports used across presentation components (`Navbar.jsx`, `BookNowButton.jsx`, `LoginPage.jsx`) for session reading and sign-in operations.

---

## 4. End-to-End Authentication Workflows

### 4.1 Email and Password Registration (`src/app/(safety)/registration/page.jsx`)

1. **User Input & Validation:** The user submits name, email, password, and uploads a profile image.
   - Client-side password rules enforce minimum 8 characters, at least 1 uppercase letter, 1 lowercase letter, and 1 number.
   - Profile image is uploaded directly to ImgBB (`https://api.imgbb.com/1/upload`), returning a hosted URL.
2. **Registration Request:** The component calls `authClient.signUp.email`:

   ```javascript
   const { data, error } = await authClient.signUp.email(
       { name, email, password, image: imageUrl },
       {
           onSuccess: async () => {
               toast.success("Registration completed successfully.");
               await authClient.signOut();
               router.push('/login');
           }
       }
   );
   ```

3. **Explicit Sign-In Requirement:** Upon successful registration, the code explicitly signs the user out via `await authClient.signOut()` and redirects to `/login`. Users are required to authenticate manually after creating an account.

### 4.2 Email and Password Sign-In (`src/app/(safety)/login/page.jsx`)

1. **Submission:** User enters email and password into the login form.
2. **Authentication Call:** The component invokes `authClient.signIn.email`:

   ```javascript
   const { data, error } = await authClient.signIn.email({
       email,
       password,
       callbackURL: "/",
   });
   ```

3. **Session Establishment:** On success, Better Auth sets a secure session cookie in the browser, displays a success toast notification, and redirects to `/`.

### 4.3 Google OAuth 2.0 Sign-In (`src/Components/GoogleLoginButton.jsx`)

1. **Initiation:** The user clicks "Login with Google" or "Register with Google" rendered by `<GoogleLoginButton />`.
2. **Social Sign-In Call:**

   ```javascript
   authClient.signIn.social({ provider: "google" });
   ```

3. **OAuth Handshake:** Better Auth redirects the browser to Google's consent screen. Following consent, Google redirects to `{BETTER_AUTH_URL}/api/auth/callback/google`.
4. **Account Linkage:** Better Auth creates or updates the user profile in `drive-fleet-auth.user` and records the OAuth provider identity in `drive-fleet-auth.account`.

### 4.4 User Sign-Out (`src/Sections/Navbar.jsx`)

1. **Trigger:** The authenticated user clicks "Logout" in the user dropdown menu or mobile navigation drawer.
2. **Sign-Out Call:**

   ```javascript
   authClient.signOut({
       fetchOptions: {
           onSuccess: () => {
               toast.success("Log out successfully!");
               window.location.reload();
               router.push("/");
           }
       }
   });
   ```

3. **Cookie Invalidation:** Better Auth clears the active session cookie, reloads the client environment, and routes the visitor to `/`.

---

## 5. JWT Token Issuance and Transmission

For API requests directed to the Express backend (`server-a9`), authentication is conveyed using standard Bearer JWT tokens:

### Client Component Token Acquisition

```javascript
// src/app/(pages)/add-car/page.jsx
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

### Server Component Token Acquisition

```javascript
// src/app/(pages)/my-added-cars/page.jsx
import { auth } from "@/lib/auth";
import { headers } from "next/headers";

const token = await auth.api.getToken({
    headers: await headers(),
});
const userToken = token?.token;

const res = await fetch(`${process.env.NEXT_PUBLIC_SERVER_URL}/added-cars/${userId}`, {
    headers: {
        authorization: `Bearer ${userToken}`,
    },
});
```

---

## 6. Backend JWKS Token Verification (`server-a9/src/middleware/auth.js`)

The backend verifies JWT signatures without maintaining a shared secret or accessing the authentication database:

```javascript
const { jwtVerify, createRemoteJWKSet } = require('jose-cjs');
const dotenv = require('dotenv');

dotenv.config();

const JWKS = createRemoteJWKSet(new URL(`${process.env.CLIENT_URL}/api/auth/jwks`));

const middleware = async (req, res, next) => {
    const authHeader = req.headers.authorization;

    if (!authHeader) {
        return res.status(401).json({ message: "Unauthorized" });
    }

    const userToken = authHeader.split(" ")[1];

    if (!userToken) {
        return res.status(401).json({ message: "Unauthorized" });
    }

    try {
        const { payload } = await jwtVerify(userToken, JWKS);
        next();
    } catch (error) {
        return res.status(403).json({ message: "Invalid token" });
    }
};

module.exports = middleware;
```

### Verification Characteristics

1. **Remote Key Resolution:** `createRemoteJWKSet` initializes a key fetcher pointing to `${CLIENT_URL}/api/auth/jwks`.
2. **Caching:** The JOSE library automatically caches fetched public keys in memory, preventing network overhead on successive requests.
3. **Payload Extraction:** Upon successful verification (`jwtVerify`), the token payload is decoded and the request is forwarded to the controller.
4. **Status Codes:**
   - `401 Unauthorized`: Returned when the `Authorization` header is missing or lacks the `Bearer <token>` format.
   - `403 Forbidden`: Returned when token verification fails due to expiration, signature mismatch, or key rotation.

For endpoint-by-endpoint route protection details, see [Route Protection](./route-protection.md).
