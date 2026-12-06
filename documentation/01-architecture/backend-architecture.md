# Backend Architecture

This document details the architectural structure, request-processing lifecycle, database connectivity, and controller responsibilities of the **DriveFleet** backend REST API (`server-a9/`), built with **Node.js** and **Express.js v5**.

---

## 1. Directory Structure and Source Organization

The backend service is structured as a modular CommonJS Node.js project:

```
server-a9/
├── index.js                      # Server entry point: loads environment and starts HTTP listener
├── package.json                  # Verified package manifest and dependencies
├── src/
│   ├── app.js                    # Express application factory, middleware, and route mounting
│   ├── config/
│   │   └── db.js                 # MongoDB Atlas client and pre-instantiated collection exports
│   ├── middleware/
│   │   └── auth.js               # JWT verification middleware using remote JWKS
│   ├── routes/
│   │   ├── carsRoutes.js         # HTTP route definitions for vehicle inventory operations
│   │   └── bookingsRoutes.js     # HTTP route definitions for reservation operations
│   └── controllers/
│       ├── carsController.js     # Business logic and MongoDB operations for vehicles
│       └── bookingsController.js # Business logic and MongoDB operations for bookings
```

---

## 2. Server Entry Point and Initialization Lifecycle

The backend application bootstrap process is coordinated between `index.js` and `src/app.js`:

```mermaid
sequenceDiagram
    autonumber
    participant Runtime as Node.js Runtime
    participant Dotenv as dotenv
    participant App as src/app.js
    participant DB as src/config/db.js
    participant Listener as HTTP Server

    Runtime->>Dotenv: dotenv.config()
    Dotenv-->>Runtime: Environment variables populated
    Runtime->>App: require('./src/app')
    App->>DB: require('./config/db')
    DB-->>App: MongoClient initialized (lazy connection)
    App-->>Runtime: Configured Express application instance
    Runtime->>Listener: app.listen(PORT, callback)
    Listener-->>Runtime: "Server running on port 5000"
    Runtime->>Runtime: run().catch(console.dir) [Connection log]
```

### Startup Responsibilities

1. **Environment Configuration (`index.js`):**
   - Calls `dotenv.config()` to read `.env` configuration.
   - Evaluates `process.env.PORT || 5000`.
2. **App Instantiation (`src/app.js`):**
   - Initializes an Express application instance (`const app = express()`).
   - Attaches global middleware: `cors()` and `express.json()`.
   - Mounts feature routers at the root path (`/`).
   - Registers root health check `GET /`.
3. **Database Client Setup (`src/config/db.js`):**
   - Configures a singleton `MongoClient` using `MONGODB_URI`.
   - Binds to database `drive-fleet` and exports pre-instantiated collection handles.
4. **Server Activation:**
   - Starts listening on the configured port.
   - The entry point exports the `app` instance (`module.exports = app`) to facilitate testing or process management.

---

## 3. Express Middleware and Request Pipeline

Every incoming HTTP request traverses an ordered middleware pipeline before reaching the target controller handler:

```mermaid
flowchart TD
    Request["Incoming HTTP Request"] --> CORS["cors() Middleware\n(Allow all origins)"]
    CORS --> JSONParser["express.json() Middleware\n(Parse incoming JSON body)"]
    JSONParser --> RouteDispatch{"Route Path Match?"}

    RouteDispatch -->|"GET /"| HealthCheck["Health Check Handler\n('DriveFleet Server is running...')"]
    RouteDispatch -->|"/all-cars*"| CarsRouter["carsRoutes.js"]
    RouteDispatch -->|"/all-bookings*"| BookingsRouter["bookingsRoutes.js"]
    RouteDispatch -->|Unmatched Path| Default404["Express Default 404 Handler"]

    subgraph CarsPipeline ["Cars Router Pipeline"]
        CarsRouter --> CarAuthCheck{"Requires Auth?"}
        CarAuthCheck -->|"Yes (POST /all-cars, GET /added-cars/:userId)"| AuthMW1["authMiddleware (JWKS / jose-cjs)"]
        CarAuthCheck -->|"No"| DirectCarController["carsController Handler"]
        AuthMW1 -->|"Valid JWT"| DirectCarController
        AuthMW1 -->|"Invalid / Missing"| AuthError1["HTTP 401 / 403 Response"]
    end

    subgraph BookingsPipeline ["Bookings Router Pipeline"]
        BookingsRouter --> BookingAuthCheck{"Requires Auth?"}
        BookingAuthCheck -->|"Yes (GET /all-bookings/:userId)"| AuthMW2["authMiddleware (JWKS / jose-cjs)"]
        BookingAuthCheck -->|"No (POST /all-bookings)"| DirectBookingController["bookingsController Handler"]
        AuthMW2 -->|"Valid JWT"| DirectBookingController
        AuthMW2 -->|"Invalid / Missing"| AuthError2["HTTP 401 / 403 Response"]
    end
```

### Global Middleware Specifications

| Middleware | Implementation | Purpose & Behavior |
| --- | --- | --- |
| **CORS** | `cors()` | Enables Cross-Origin Resource Sharing globally without origin restrictions, permitting browser requests from `http://localhost:3000`. |
| **JSON Parser** | `express.json()` | Parses incoming request payloads with `Content-Type: application/json` and populates `req.body`. |

### Route-Level Authentication Middleware (`src/middleware/auth.js`)

The `authMiddleware` intercepts protected endpoints and verifies JSON Web Tokens (JWT) issued by the Next.js Better Auth instance:

1. **Header Inspection:** Reads `req.headers.authorization`.
2. **Format Validation:** Ensures the header starts with `Bearer <token>`. Returns `401 Unauthorized` (`{ message: "Unauthorized" }`) if missing or malformed.
3. **Cryptographic JWKS Verification:** Uses `jose-cjs` to verify the token signature against the remote public key set at `${process.env.CLIENT_URL}/api/auth/jwks`.
4. **Resolution:**
   - On success: Calls `next()` to transfer control to the controller.
   - On failure (expired/tampered): Returns `403 Forbidden` (`{ message: "Invalid token" }`).

---

## 4. Route Modules and Controller Mapping

All backend routes are organized into two dedicated router modules mounted at `/`:

```javascript
// src/app.js
app.use('/', carsRoutes);
app.use('/', bookingsRoutes);
```

### Comprehensive Route-to-Controller Mapping Table

| HTTP Method | Route Pattern | Router Module | Controller Function | Auth Middleware | Database Operation |
| --- | --- | --- | --- | --- | --- |
| `GET` | `/` | `src/app.js` | Inline Handler | None | None (Health status text) |
| `GET` | `/all-cars` | `carsRoutes.js` | `getAllCars` | None | `carsCollection.find(query).toArray()` |
| `POST` | `/all-cars` | `carsRoutes.js` | `addCar` | **Attached** | `carsCollection.insertOne(carData)` |
| `GET` | `/available-cars` | `carsRoutes.js` | `getAvailableCars` | None | `carsCollection.find({ Status: "Available" }).limit(6)` |
| `GET` | `/all-cars/:id` | `carsRoutes.js` | `getCarById` | None | `carsCollection.findOne({ _id: new ObjectId(id) })` |
| `GET` | `/added-cars/:userId` | `carsRoutes.js` | `getAddedCarsByUser` | **Attached** | `carsCollection.find({ userId }).toArray()` |
| `DELETE` | `/all-cars/:id` | `carsRoutes.js` | `deleteCar` | None | `carsCollection.deleteOne({ _id: new ObjectId(id) })` |
| `PATCH` | `/all-cars/:carId` | `carsRoutes.js` | `updateCar` | None | `carsCollection.updateOne({ _id: new ObjectId(carId) }, { $set: carData })` |
| `POST` | `/all-bookings` | `bookingsRoutes.js` | `addBooking` | None | `bookingsCollection.insertOne(Data)` + `$inc BookBy` |
| `GET` | `/all-bookings/:userId` | `bookingsRoutes.js` | `getBookingsByUser` | **Attached** | `bookingsCollection.find({ userId }).toArray()` |

---

## 5. MongoDB Connection and Data Access (`src/config/db.js`)

Database operations are centralized in `src/config/db.js`:

```javascript
const { MongoClient, ServerApiVersion } = require('mongodb');
const dotenv = require('dotenv');

dotenv.config();

const uri = process.env.MONGODB_URI;

const client = new MongoClient(uri, {
    serverApi: {
        version: ServerApiVersion.v1,
        strict: true,
        deprecationErrors: true,
    }
});

const db = client.db('drive-fleet');
const carsCollection = db.collection('all-cars');
const bookingsCollection = db.collection('drive-fleet-bookings');

module.exports = {
    client,
    carsCollection,
    bookingsCollection
};
```

### Connection Characteristics

- **Driver Version:** Official MongoDB Node.js driver v7 (`^7.2.0`).
- **Server API Version:** Configured with `ServerApiVersion.v1` in strict mode (`deprecationErrors: true`).
- **Connection Management:** Connection is maintained via connection pooling managed internally by `MongoClient`. The client connects lazily upon the initial query execution.
- **Pre-instantiated Handles:** Controllers import pre-instantiated collection handles (`carsCollection`, `bookingsCollection`) rather than instantiating connections on each request.

---

## 6. Business Logic, Validation, and Type Conversion

The backend controllers implement business rules, parameter transformation, and query composition:

### Dynamic Filtering (`getAllCars`)

The `getAllCars` controller builds an elastic query object based on optional query parameters:

```javascript
const query = {};
if (search) {
    query.Name = {
        $regex: search,
        $options: "i" // Case-insensitive matching
    };
}
if (type) {
    query.Type = type; // Exact string category matching
}
```

### Identifier Conversion to `ObjectId`

MongoDB document lookup and mutation require 24-character hexadecimal IDs to be wrapped in `mongodb.ObjectId`:

- `getCarById`: `new ObjectId(req.params.id)`
- `deleteCar`: `new ObjectId(req.params.id)`
- `updateCar`: `new ObjectId(req.params.carId)`
- `addBooking`: `new ObjectId(req.body.CarId)` (converts string representation for counter increment)

### Side-Effect Counter Increment (`addBooking`)

When a booking is recorded, the controller performs a secondary update on `carsCollection`:

```javascript
const result = await bookingsCollection.insertOne(Data);

if (result.insertedId) {
    await carsCollection.updateOne(
        { _id: new ObjectId(Data.CarId) },
        { $inc: { BookBy: +1 } }
    );
}
```

*Note on atomicity:* This sequential two-step operation is executed without a multi-document transaction.

---

## 7. Response Structure and Error-Handling Behavior

The backend's error handling and response formatting exhibits the following verified implementation characteristics:

### 1. Controlled Exception Handling (`getAllCars`)

The `getAllCars` controller wraps database retrieval in a `try/catch` block:

- Success: Responds with HTTP 200 and an array of matching car objects.
- Failure: Logs to `console.error` and responds with HTTP 404:

  ```json
  { "error": "Failed to fetch cars data" }
  ```

### 2. Standard Native Driver Passthrough Responses

All other controller functions (`addCar`, `getAvailableCars`, `getCarById`, `getAddedCarsByUser`, `deleteCar`, `updateCar`, `addBooking`, `getBookingsByUser`) return MongoDB driver response objects directly via `res.json()`:

- `insertOne` returns: `{ acknowledged: true, insertedId: "..." }`
- `updateOne` returns: `{ acknowledged: true, matchedCount: 1, modifiedCount: 1, upsertedId: null }`
- `deleteOne` returns: `{ acknowledged: true, deletedCount: 1 }`

### 3. Unhandled Exception Propagation

Controllers other than `getAllCars` do not enclose operations in `try/catch` blocks. In Express v5, unhandled promise rejections are automatically passed to Express's built-in default error handler, resulting in an HTTP 500 response if a database query fails or an invalid `ObjectId` string is provided.

For full API endpoint specifications and schema contracts, see [API Reference](../03-api-and-contracts/api-reference.md).
