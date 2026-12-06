# System Overview

This document provides a comprehensive overview of the **DriveFleet** system architecture, defining the core system responsibilities, application boundaries, verified technologies, startup routines, inter-service communications, database partitioning, and external integrations.

---

## 1. System Responsibilities and Core Capabilities

DriveFleet is an end-to-end digital car rental platform designed to serve both rental customers and private vehicle hosts. The platform combines public discovery, secure user identity management, multi-role vehicle listings, and reservation processing into a unified distributed application.

### Key Functional Responsibilities

| Functional Area | Description | Primary Subsystem |
| --- | --- | --- |
| **Vehicle Discovery & Search** | Public browsing of rental inventory, full-text substring filtering by vehicle name, and category filtering across vehicle types. | Frontend (SSR/RSC) & Backend REST API |
| **Vehicle Details & Availability** | Detailed specifications display, real-time rental pricing, availability status tags, and host attribution. | Frontend (RSC) & Backend REST API |
| **Vehicle Listing & Management** | Authenticated user submission of rental vehicles, image uploads, price/capacity configurations, and post-listing updates or removals. | Frontend (Client Form) & Backend REST API |
| **Reservation Lifecycle** | Booking workflow supporting driver options ("Yes" / "No"), reservation notes, and automated vehicle booking counters (`BookBy`). | Frontend (HeroUI Modal) & Backend REST API |
| **Identity & Access Management** | Email/password credentials, Google OAuth 2.0 social authentication, cryptographically signed JWT sessions, and JWKS public key distribution. | Better Auth on Next.js & Express Middleware |
| **Media Hosting & Storage** | Direct browser-to-cloud vehicle and profile image upload handling. | ImgBB Cloud API |

---

## 2. Distributed Architecture and Service Boundaries

The DriveFleet project is organized as a multi-tier distributed application comprising two independent services communicating over HTTP:

1. **Frontend Service (`Drive-Fleet/`)**: A Next.js 16 application running React 19. It handles server-side page rendering, interactive client UI, edge middleware routing guards, and hosts the full Better Auth authentication engine.
2. **Backend Service (`server-a9/`)**: A lightweight Node.js and Express.js REST API server. It is responsible for vehicle inventory queries, booking persistence, and JWT verification against the frontend's public key infrastructure.

```mermaid
flowchart TB
    subgraph ClientTier ["Client Tier (Browser)"]
        BrowserUI["Web Browser\n(Next.js Client Components)"]
        AuthClient["Better Auth Client\n(jwtClient / Session Store)"]
    end

    subgraph ExternalServices ["External Services"]
        GoogleOAuth["Google Cloud Identity\n(OAuth 2.0 Provider)"]
        ImgBBApi["ImgBB Cloud Storage\n(Image Hosting API)"]
    end

    subgraph FrontendApp ["Frontend Application: Drive-Fleet (Port 3000)"]
        AppRouter["Next.js 16 App Router\n(RSC & Server Actions)"]
        RouteGuard["Proxy Middleware\n(src/proxy.js)"]
        BetterAuthServer["Better Auth Server Engine\n(src/lib/auth.js)"]
        JWKSEndpoint["JWKS Distribution Endpoint\n(/api/auth/jwks)"]
    end

    subgraph BackendApp ["Backend Application: server-a9 (Port 5000)"]
        ExpressServer["Express.js 5 REST Server\n(src/app.js)"]
        AuthMiddleware["JWT Middleware\n(jose-cjs / remote JWKS)"]
        CarsController["Cars Controller\n(src/controllers/carsController.js)"]
        BookingsController["Bookings Controller\n(src/controllers/bookingsController.js)"]
    end

    subgraph DatabaseTier ["Database Tier: MongoDB Atlas Cluster"]
        AuthDB[("drive-fleet-auth Database\n• user\n• session\n• account")]
        AppDB[("drive-fleet Database\n• all-cars\n• drive-fleet-bookings")]
    end

    %% Client Interactions
    BrowserUI -->|"1. Web Traffic (HTTP/SSR)"| AppRouter
    BrowserUI -->|"2. Direct Image Uploads"| ImgBBApi
    BrowserUI -->|"3. Social Sign-in Redirect"| GoogleOAuth
    BrowserUI -->|"4. REST API Calls (Bearer JWT)"| ExpressServer
    AuthClient <-->|"5. Session / Token Requests"| BetterAuthServer

    %% Frontend Internal & Outbound
    AppRouter --> RouteGuard
    BetterAuthServer <-->|"Auth Collections"| AuthDB
    GoogleOAuth -.->|"OAuth Callback"| BetterAuthServer
    AppRouter -->|"Server-Side REST Calls (RSC)"| ExpressServer

    %% Backend Operations
    ExpressServer --> AuthMiddleware
    AuthMiddleware -->|"Fetch JWKS Public Keys"| JWKSEndpoint
    AuthMiddleware --> CarsController
    AuthMiddleware --> BookingsController
    CarsController <-->|"Query / Insert / Update Cars"| AppDB
    BookingsController <-->|"Insert Bookings & Inc BookBy"| AppDB
```

---

## 3. Verified Technology Stack and Runtime Versions

The dependencies and runtimes below are verified directly against `Drive-Fleet/package.json` and `server-a9/package.json`:

### Frontend Technologies (`Drive-Fleet`)

| Package / Library | Verified Version | Architectural Role |
| --- | --- | --- |
| **`next`** | `16.2.6` | Application framework (App Router, Server Components, API routes) |
| **`react`** | `19.2.4` | Core UI library |
| **`react-dom`** | `19.2.4` | DOM renderer for React 19 |
| **`better-auth`** | `^1.6.11` | Server-side authentication engine and JWT issuer |
| **`@better-auth/mongo-adapter`** | `^1.6.11` | MongoDB persistence adapter for Better Auth |
| **`mongodb`** | `^7.2.0` | Official Node.js driver for MongoDB Atlas access |
| **`tailwindcss`** | `^4` | Utility-first styling framework |
| **`daisyui`** | `^5.5.19` | Tailwind component styling classes and themes |
| **`@heroui/react`** | `^3.0.5` | Specialized UI primitives (Modal, AlertDialog, Table, Form inputs) |
| **`@heroui/styles`** | `^3.0.5` | Style foundations for HeroUI components |
| **`@gravity-ui/icons`** | `^2.18.0` | UI icon set (Check, Eye, EyeSlash, TrashBin) |
| **`react-icons`** | `^5.6.0` | Extended icon sets (Ionicons, FontAwesome, Feather Icons) |
| **`react-hot-toast`** | `^2.6.0` | Client-side feedback and notification system |
| **`react-fast-marquee`** | `^1.6.5` | Hardware-accelerated scrolling carousel for testimonials |
| **`babel-plugin-react-compiler`** | `1.0.0` | Next-generation React memoization compiler |

### Backend Technologies (`server-a9`)

| Package / Library | Verified Version | Architectural Role |
| --- | --- | --- |
| **`express`** | `^5.2.1` | HTTP REST server framework and route dispatching |
| **`mongodb`** | `^7.2.0` | Native MongoDB client driver for application data collections |
| **`jose-cjs`** | `^6.2.3` | CommonJS-compatible JOSE library for remote JWKS token verification |
| **`cors`** | `^2.8.6` | Express middleware enabling cross-origin browser requests |
| **`dotenv`** | `^17.4.2` | Environment configuration manager |

---

## 4. Application Entry Points and Startup Lifecycle

### Backend Startup (`server-a9/index.js`)

1. **Environment Loading:** `dotenv.config()` reads key-value pairs from `server-a9/.env`.
2. **App Instantiation:** The Express instance exported by `src/app.js` is imported.
3. **Database Client Initialization:** `src/config/db.js` initializes a `MongoClient` with `ServerApiVersion.v1`. Connection happens lazily upon the first executed query.
4. **Port Binding:** The server listens on `process.env.PORT` (falling back to `5000` if undefined) and logs:

   ```text
   Server running on port 5000
   ```

5. **Connection Logging:** A placeholder asynchronous routine `run()` executes concurrently, logging connection readiness to standard output.

### Frontend Startup (`Drive-Fleet`)

1. **Configuration Processing:** Next.js parses `next.config.mjs`, enabling the React Compiler and setting remote image host matching patterns (`hostname: "***"`).
2. **Root Layout Mounting (`src/app/layout.js`):** The application loads Google Geist fonts, applies the DaisyUI `light` theme to `<html>`, mounts the site-wide `<Navbar />` and `<Footer />`, and initializes the `<Toaster />` container.
3. **App Router Activation:** Routes under `src/app/(pages)` and `src/app/(safety)` are compiled for server-side streaming and client hydration.
4. **Auth Endpoint Initialization (`src/app/api/auth/[...all]/route.js`):** Better Auth initializes its catch-all route handler, connecting to the `drive-fleet-auth` database.

---

## 5. Subsystem Communication and Data Protocols

### Protocol 1: Server-Side Rendering Queries (Frontend RSC → Backend)

When rendering catalog pages like `/explore-cars` or `/explore-cars/[id]`, Next.js Server Components initiate direct HTTP requests to the Express backend (`NEXT_PUBLIC_SERVER_URL`):

- Fetch requests use standard Node.js `fetch` with `cache: "no-store"` for dynamic data.
- User-specific Server Components (`my-added-cars`, `my-bookings`) extract the session token via `auth.api.getToken({ headers: await headers() })` and supply the header `authorization: Bearer <userToken>`.

### Protocol 2: Client-Side Interactive Operations (Browser → Backend)

Client components trigger asynchronous fetch requests directly from the user's browser:

- **Adding a Vehicle:** `AddCarPage.jsx` fetches `authClient.token()` and dispatches `POST /all-cars` with the JSON payload and Bearer token.
- **Booking a Vehicle:** `BookNowButton.jsx` dispatches `POST /all-bookings` with booking details and user ID.
- **Modifying/Deleting Listings:** `UpdateAddedCar.jsx` sends `PATCH /all-cars/:carId` and `DeleteAddedCar.jsx` sends `DELETE /all-cars/:id`.

### Protocol 3: Authentication and Token Verification (Backend → Frontend JWKS)

To avoid sharing database credentials or secret signing keys between services, the Express backend verifies JWTs cryptographically:

1. When a protected route is requested, `authMiddleware` intercepts the HTTP header `authorization: Bearer <token>`.
2. The middleware fetches the JSON Web Key Set (JWKS) from `${CLIENT_URL}/api/auth/jwks`.
3. The remote key set is cached using `createRemoteJWKSet` from `jose-cjs`.
4. If valid, the request proceeds to the controller; if expired or forged, the backend returns HTTP 401 or 403.

---

## 6. Database Separation and Storage Architecture

DriveFleet enforces a logical separation between authentication state and application domain data using two distinct databases on the same MongoDB Atlas cluster:

```
MongoDB Atlas Cluster
├── Database: "drive-fleet" (Application Domain Data)
│   ├── Collection: "all-cars"
│   │   └── Vehicle listings, pricing, specs, availability, host userId
│   └── Collection: "drive-fleet-bookings"
│       └── Booking reservations, driver choices, special notes, timestamps
│
└── Database: "drive-fleet-auth" (Authentication & Identity)
    ├── Collection: "user"
    │   └── User profiles, credential records, profile image links
    ├── Collection: "session"
    │   └── Active session tokens, expiry timestamps, cookie cache markers
    └── Collection: "account"
        └── OAuth provider linkage records (Google OAuth profiles)
```

- **`drive-fleet` Database:** Controlled directly by application controllers via `src/config/db.js`. Collections are dynamically created upon the first document write.
- **`drive-fleet-auth` Database:** Managed exclusively by Better Auth's MongoDB adapter (`@better-auth/mongo-adapter`). The application does not manually write to this database.

---

## 7. External Services and Third-Party Dependencies

```mermaid
sequenceDiagram
    autonumber
    actor User as User Browser
    participant FE as Next.js Frontend
    participant ImgBB as ImgBB Cloud API
    participant Google as Google OAuth 2.0
    participant BE as Express Backend
    participant Mongo as MongoDB Atlas

    %% Image Upload Flow
    rect rgb(240, 248, 255)
    Note over User,ImgBB: Image Upload Integration
    User->>ImgBB: POST /1/upload?key=NEXT_PUBLIC_IMAGE_UPLOAD_API (FormData)
    ImgBB-->>User: 200 OK (data.url)
    end

    %% OAuth Flow
    rect rgb(255, 250, 240)
    Note over User,Google: Google OAuth Integration
    User->>FE: Click "Login with Google"
    FE->>Google: Redirect to accounts.google.com/o/oauth2/v2/auth
    Google-->>FE: Callback with authorization code
    FE->>Mongo: Create / Update user in drive-fleet-auth
    FE-->>User: Establish Session Cookie
    end

    %% Protected API Flow
    rect rgb(245, 255, 245)
    Note over User,BE: Protected API Interaction
    User->>BE: POST /all-cars (Bearer JWT)
    BE->>FE: GET /api/auth/jwks (Fetch public keys)
    FE-->>BE: Return Public JWKS
    BE->>BE: Verify JWT with jose-cjs
    BE->>Mongo: insertOne into drive-fleet.all-cars
    BE-->>User: 200 OK (acknowledged)
    end
```

### ImgBB API

- **Purpose:** Cloud image hosting for vehicle photos and user profile pictures.
- **Mechanism:** Direct browser-to-API upload using `FormData` and `fetch`.
- **Config:** `NEXT_PUBLIC_IMAGE_UPLOAD_API` stored in `Drive-Fleet/.env`.

### Google Cloud OAuth 2.0

- **Purpose:** Federated social login for one-click user sign-in.
- **Mechanism:** OAuth 2.0 Authorization Code Flow managed by Better Auth.
- **Config:** `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` stored in `Drive-Fleet/.env`.

---

## 8. Runtime Configuration and Ports

| Service / Subsystem | Default Port | Environment Key | Configuration Location |
| --- | --- | --- | --- |
| **Frontend Development Server** | `3000` | `PORT` (Next.js default) | `Drive-Fleet/` |
| **Backend Express Server** | `5000` | `PORT` | `server-a9/.env` |
| **Frontend Public Base URL** | `http://localhost:3000` | `BETTER_AUTH_URL` | `Drive-Fleet/.env` |
| **Backend Target URL (Client)** | `http://localhost:5000` | `NEXT_PUBLIC_SERVER_URL` | `Drive-Fleet/.env` |
| **Frontend Target URL (Backend)** | `http://localhost:3000` | `CLIENT_URL` | `server-a9/.env` |
| **MongoDB Atlas Connection** | `27017` (SRV) | `MONGODB_URI` | Both `.env` files |

For detailed operational guidance, see [Environment Configuration](../05-operations-and-setup/environment-configuration.md) and [Developer Handbook](../05-operations-and-setup/developer-handbook.md).
