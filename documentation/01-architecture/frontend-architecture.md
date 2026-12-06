# Frontend Architecture

This document details the architecture and implementation of the **DriveFleet** frontend application (`Drive-Fleet/`), built with **Next.js 16** and **React 19** using the App Router architecture.

---

## 1. Directory Structure and Source Organization

The frontend codebase is organized under `src/` to separate route handlers, reusable presentation components, layout sections, authentication helpers, and server proxy middleware:

```
Drive-Fleet/
├── public/                              # Static brand assets, car manufacturer partner logos
├── src/
│   ├── app/                             # Next.js App Router root
│   │   ├── layout.js                    # Global Root Layout (Fonts, Navbar, Footer, Toaster)
│   │   ├── page.js                      # Landing Page (/)
│   │   ├── globals.css                  # Core CSS styling and Tailwind imports
│   │   ├── error.jsx                    # Global Error Boundary fallback
│   │   ├── not-found.jsx                # Global 404 Route handler
│   │   │
│   │   ├── (pages)/                     # Route Group: Main platform features
│   │   │   ├── loading.js               # Shared Suspense loading fallback for (pages)
│   │   │   ├── explore-cars/
│   │   │   │   ├── page.jsx             # /explore-cars — Filterable vehicle catalogue (RSC)
│   │   │   │   └── [id]/
│   │   │   │       └── page.jsx         # /explore-cars/:id — Vehicle specifications & booking (RSC)
│   │   │   ├── add-car/
│   │   │   │   └── page.jsx             # /add-car — Vehicle listing creation form (Client)
│   │   │   ├── my-added-cars/
│   │   │   │   └── page.jsx             # /my-added-cars — Host management dashboard (RSC)
│   │   │   └── my-bookings/
│   │   │       └── page.jsx             # /my-bookings — Customer reservations dashboard (RSC)
│   │   │
│   │   ├── (safety)/                    # Route Group: Public authentication entry points
│   │   │   ├── login/
│   │   │   │   └── page.jsx             # /login — User sign-in interface (Client)
│   │   │   └── registration/
│   │   │       └── page.jsx             # /registration — Account registration interface (Client)
│   │   │
│   │   └── api/
│   │       └── auth/
│   │           └── [...all]/
│   │               └── route.js         # Better Auth Next.js API catch-all handler
│   │
│   ├── Components/                      # Reusable functional React components
│   │   ├── BookNowButton.jsx            # Booking trigger button and reservation HeroUI modal
│   │   ├── BookingTable.jsx             # Tabular reservation display using HeroUI Table
│   │   ├── CarCard.jsx                  # Standard vehicle inventory presentation card
│   │   ├── DeleteAddedCar.jsx           # Listing deletion trigger with HeroUI AlertDialog
│   │   ├── GoogleLoginButton.jsx        # OAuth trigger button for social sign-in
│   │   ├── Loading.jsx                  # Branded car animation loading spinner
│   │   ├── MyAddedCarsCard.jsx          # Host vehicle card with edit and delete controls
│   │   ├── SearchFilter.jsx             # Interactive query filter toolbar (Name & Type)
│   │   └── UpdateAddedCar.jsx           # Vehicle modification modal form
│   │
│   ├── Sections/                        # Large page sections and structural layout blocks
│   │   ├── Navbar.jsx                   # Responsive sticky navbar with auth state and drawer
│   │   ├── Footer.jsx                   # Multi-column footer with navigation and social links
│   │   ├── Hero.jsx                     # Top banner with primary CTA
│   │   ├── AvailableCars.jsx            # Async server component fetching featured inventory
│   │   ├── OurFleetPartners.jsx         # Brand partner showcase (BMW, Tesla, Toyota, Hyundai)
│   │   └── Reviews.jsx                  # Auto-scrolling customer testimonials marquee
│   │
│   ├── lib/                             # Authentication libraries and client instances
│   │   ├── auth.js                      # Server-side Better Auth initialization & MongoDB adapter
│   │   └── auth-client.js               # Client-side Better Auth React hooks and JWT plugin
│   │
│   └── proxy.js                         # Server-side route guard middleware
│
├── next.config.mjs                      # Next.js runtime configuration (React Compiler, image hosts)
├── postcss.config.mjs                  # PostCSS configuration for Tailwind CSS v4
└── package.json                         # Verified dependencies and build scripts
```

---

## 2. App Router Architecture and Route Groups

Next.js App Router utilizes parenthesis-wrapped directory names (`(group)`) to organize routes logically without injecting path segments into the public URL:

```mermaid
flowchart TD
    subgraph Root ["Root Layout (src/app/layout.js)"]
        Nav["<Navbar /> (Client)"]
        Toast["<Toaster /> (react-hot-toast)"]
        Foot["<Footer /> (Client)"]
    end

    subgraph PagesGroup ["(pages) Route Group — Main Features"]
        Loading["loading.js (Shared Suspense Fallback)"]
        Explore["/explore-cars\n(explore-cars/page.jsx - RSC)"]
        CarDetail["/explore-cars/:id\n(explore-cars/[id]/page.jsx - RSC)"]
        AddCar["/add-car\n(add-car/page.jsx - Client)"]
        MyCars["/my-added-cars\n(my-added-cars/page.jsx - RSC)"]
        MyBookings["/my-bookings\n(my-bookings/page.jsx - RSC)"]
    end

    subgraph SafetyGroup ["(safety) Route Group — Auth Pages"]
        Login["/login\n(login/page.jsx - Client)"]
        Reg["/registration\n(registration/page.jsx - Client)"]
    end

    subgraph AuthAPI ["API Routes"]
        BetterAuthHandler["/api/auth/[...all]\n(route.js)"]
    end

    Root --> PagesGroup
    Root --> SafetyGroup
    Root --> AuthAPI
    PagesGroup --> Loading
```

### Route Groups Breakdown

1. **`(pages)` Group:** Encompasses all core operational features. Shares `src/app/(pages)/loading.js` which mounts `<Loading />` whenever Server Components within this group are streaming data over HTTP.
2. **`(safety)` Group:** Houses unauthenticated onboarding routes (`/login`, `/registration`). These routes are segregated so they remain cleanly accessible without risk of recursive middleware redirects.
3. **`api/auth/[...all]`:** Standard catch-all route mapping all authentication endpoints (`/api/auth/sign-in`, `/api/auth/sign-up`, `/api/auth/jwks`, `/api/auth/token`, etc.) directly to Better Auth's handler.

---

## 3. Server Components vs. Client Components

DriveFleet leverages React 19 Server Components (RSC) for efficient initial page rendering and SEO, while designating components with `"use client"` where local state, event listeners, or browser APIs are required.

### Rendering Architecture Matrix

| Route / Component | File Location | Component Type | Primary Rationale |
| --- | --- | --- | --- |
| **Root Layout** | `src/app/layout.js` | Server Component | Wraps document structure, injects fonts, mounts client shells. |
| **Home Page** | `src/app/page.js` | Server Component | Composes home sections without client-side state. |
| **Hero Section** | `src/Sections/Hero.jsx` | Server Component | Static visual headline and promotional call to action. |
| **Available Cars** | `src/Sections/AvailableCars.jsx` | Async Server Component | Performs direct server-side fetch to `GET /available-cars`. |
| **Fleet Partners** | `src/Sections/OurFleetPartners.jsx` | Server Component | Static asset presentation for brand partners. |
| **Reviews Section** | `src/Sections/Reviews.jsx` | Server Component | Server-rendered structure wrapping `react-fast-marquee`. |
| **Explore Cars** | `src/app/(pages)/explore-cars/page.jsx` | Async Server Component | Reads `searchParams`, queries `GET /all-cars?search=&type=`. |
| **Car Details** | `src/app/(pages)/explore-cars/[id]/page.jsx` | Async Server Component | Fetches vehicle document by dynamic parameter ID. |
| **Add Car Page** | `src/app/(pages)/add-car/page.jsx` | **Client Component** | Form management, drag-and-drop file upload, ImgBB API calls. |
| **My Added Cars** | `src/app/(pages)/my-added-cars/page.jsx` | Async Server Component | Reads server session & token via `headers()`, queries backend. |
| **My Bookings** | `src/app/(pages)/my-bookings/page.jsx` | Async Server Component | Reads server session & token via `headers()`, queries backend. |
| **Login Page** | `src/app/(safety)/login/page.jsx` | **Client Component** | Form state, password visibility toggle, Better Auth sign-in. |
| **Registration Page** | `src/app/(safety)/registration/page.jsx` | **Client Component** | Form state, image upload, Better Auth registration. |
| **Navbar** | `src/Sections/Navbar.jsx` | **Client Component** | `useSession()`, mobile drawer toggle, active link detection. |
| **Footer** | `src/Sections/Footer.jsx` | **Client Component** | `usePathname()` for dynamic route link styling. |
| **SearchFilter** | `src/Components/SearchFilter.jsx` | **Client Component** | `useRouter()`, `useSearchParams()` for URL query parameter sync. |
| **BookNowButton** | `src/Components/BookNowButton.jsx` | **Client Component** | HeroUI Modal state, radio selections, reservation submission. |
| **BookingTable** | `src/Components/BookingTable.jsx` | **Client Component** | Interactive data grid rendering with HeroUI Table. |
| **DeleteAddedCar** | `src/Components/DeleteAddedCar.jsx` | **Client Component** | HeroUI AlertDialog confirmation and DELETE API trigger. |
| **UpdateAddedCar** | `src/Components/UpdateAddedCar.jsx` | **Client Component** | Modal form state, image upload, PATCH API trigger. |

---

## 4. State Management and Data Fetching Patterns

DriveFleet deliberately avoids complex global state management libraries (such as Redux or Zustand), opting instead for standard web platform and React 19 primitives:

```mermaid
flowchart LR
    subgraph ServerSideFetching ["Server-Side Data Fetching"]
        RSC["Server Components\n(explore-cars, my-added-cars)"]
        HeadersHelper["headers() Helper"]
        AuthServerLib["auth.api.getSession()\nauth.api.getToken()"]
        ExpressBackend["Express REST API"]

        RSC --> HeadersHelper
        HeadersHelper --> AuthServerLib
        AuthServerLib -->|"Bearer Token"| RSC
        RSC -->|"fetch(..., { cache: 'no-store' })"| ExpressBackend
    end

    subgraph ClientSideState ["Client-Side State Management"]
        ClientComp["Client Components\n(AddCar, SearchFilter, BookNow)"]
        ReactState["React useState / useRef"]
        AuthHook["authClient.useSession()"]
        URLState["URLSearchParams\n(router.push)"]

        ClientComp --> ReactState
        ClientComp --> AuthHook
        ClientComp --> URLState
    end
```

### Pattern 1: Server-Side Data Fetching with Dynamic Revalidation

All data-fetching pages execute on the server during request time:

```javascript
// Example from src/app/(pages)/explore-cars/page.jsx
const res = await fetch(
  `${process.env.NEXT_PUBLIC_SERVER_URL}/all-cars?${query.toString()}`,
  { cache: "no-store" }
);
const allCars = await res.json();
```

- `{ cache: "no-store" }` prevents Next.js from caching stale inventory, ensuring up-to-date availability and pricing.

### Pattern 2: Server-Side Session and Token Extraction

Protected server pages (`my-added-cars`, `my-bookings`) authenticate without browser round-trips:

```javascript
// Example from src/app/(pages)/my-added-cars/page.jsx
const session = await auth.api.getSession({ headers: await headers() });
const token = await auth.api.getToken({ headers: await headers() });

const userToken = token?.token;
const userId = session?.user?.id;

const res = await fetch(`${process.env.NEXT_PUBLIC_SERVER_URL}/added-cars/${userId}`, {
  headers: { authorization: `Bearer ${userToken}` }
});
```

### Pattern 3: URL as State for Search & Filtering

The `<SearchFilter />` component synchronizes filter inputs with browser query parameters using Next.js navigation hooks:

- Updates URL parameters with `router.push(path, { scroll: false })`.
- Changes trigger parent Server Component (`explore-cars/page.jsx`) re-execution without requiring client-side data stores.

---

## 5. UI Libraries, Design System, and Styling

DriveFleet adopts a modern, high-contrast visual design language utilizing three layered styling tools:

1. **Tailwind CSS v4:** Configured via `@tailwindcss/postcss` in `postcss.config.mjs`. Provides low-level utility styling, responsive flexbox/grid containers, and color tokens.
2. **DaisyUI v5 (`daisyui`):** Enforces component primitives, semantic badges (`badge-success`, `badge-warning`), dividers, and buttons. Root layout binds `data-theme="light"`.
3. **HeroUI v3 (`@heroui/react`):** Powers complex accessible components:
   - `Modal`, `Modal.Container`, `Modal.Dialog`, `Modal.Header`, `Modal.Body`, `Modal.Footer`
   - `AlertDialog` for dangerous actions (vehicle deletion)
   - `Table`, `TableHeader`, `TableColumn`, `TableBody`, `TableRow`, `TableCell`
   - Accessible form controls: `TextField`, `Input`, `TextArea`, `InputGroup`, `FieldError`, `Label`
4. **Primary Brand Palette:**
   - Deep Midnight Navy: `#0D0D33` (used for headings, dark cards, gradient start)
   - Electric Royal Blue: `#0033FF` (used for interactive buttons, accents, gradient end)
   - Linear Gradient: `bg-linear-to-r from-[#0D0D33] to-[#0033FF]`
5. **Micro-Animations and Typography:**
   - Fonts: Geist Sans and Geist Mono configured via `next/font/google`.
   - Continuous marquee scrolling via `react-fast-marquee`.
   - Toast alerts positioned globally via `react-hot-toast`.

---

## 6. Route-to-Component Mapping Reference

The following table provides a complete mapping of every frontend URL route to its implementing component, layout group, rendering model, and access requirements:

| URL Route | Route Group | Implementing File | Component Type | Access Level |
| --- | --- | --- | --- | --- |
| `/` | Root | `src/app/page.js` | Server Component | Public |
| `/explore-cars` | `(pages)` | `src/app/(pages)/explore-cars/page.jsx` | Async Server Component | Public |
| `/explore-cars/:id` | `(pages)` | `src/app/(pages)/explore-cars/[id]/page.jsx` | Async Server Component | Public |
| `/add-car` | `(pages)` | `src/app/(pages)/add-car/page.jsx` | Client Component | **Protected** (Session required) |
| `/my-added-cars` | `(pages)` | `src/app/(pages)/my-added-cars/page.jsx` | Async Server Component | **Protected** (Session required) |
| `/my-bookings` | `(pages)` | `src/app/(pages)/my-bookings/page.jsx` | Async Server Component | **Protected** (Session required) |
| `/login` | `(safety)` | `src/app/(safety)/login/page.jsx` | Client Component | Public (Unauthenticated) |
| `/registration` | `(safety)` | `src/app/(safety)/registration/page.jsx` | Client Component | Public (Unauthenticated) |
| `/api/auth/[...all]` | Root API | `src/app/api/auth/[...all]/route.js` | API Route Handler | Public / Delegated |

For detailed documentation on authentication mechanisms, see [Authentication Flow](../02-security-and-auth/authentication-flow.md) and [Route Protection](../02-security-and-auth/route-protection.md).
