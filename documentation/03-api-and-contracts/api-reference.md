# API Reference

This document provides a comprehensive technical contract specification for the **DriveFleet** REST API hosted by the backend application (`server-a9/`).

**Base URL:**

- Development Default: `http://localhost:5000`
- Configured via `NEXT_PUBLIC_SERVER_URL` in the frontend environment.

---

## 1. Master Endpoint Index

| Method | Endpoint Path | Controller Handler | Auth Middleware | Description |
| --- | --- | --- | --- | --- |
| `GET` | [`/`](#1-system-health-check) | Inline (`src/app.js`) | None | Basic server health and liveness confirmation. |
| `GET` | [`/all-cars`](#2-list-all-cars) | `getAllCars` | None | Fetch all cars with optional `search` and `type` filters. |
| `POST` | [`/all-cars`](#3-add-a-car) | `addCar` | **Yes** | Create a new vehicle listing document. |
| `GET` | [`/available-cars`](#4-list-available-cars) | `getAvailableCars` | None | Fetch up to 6 vehicles with `Status: "Available"`. |
| `GET` | [`/all-cars/:id`](#5-get-car-by-id) | `getCarById` | None | Retrieve a single vehicle by MongoDB `ObjectId`. |
| `GET` | [`/added-cars/:userId`](#6-get-cars-added-by-user) | `getAddedCarsByUser` | **Yes** | Fetch all vehicles listed by a specific user. |
| `DELETE` | [`/all-cars/:id`](#7-delete-a-car) | `deleteCar` | None | Remove a vehicle listing by MongoDB `ObjectId`. |
| `PATCH` | [`/all-cars/:carId`](#8-update-a-car) | `updateCar` | None | Partially update vehicle fields by MongoDB `ObjectId`. |
| `POST` | [`/all-bookings`](#9-create-a-booking) | `addBooking` | None | Record a reservation and increment vehicle `BookBy`. |
| `GET` | [`/all-bookings/:userId`](#10-get-bookings-by-user) | `getBookingsByUser` | **Yes** | Retrieve all reservations for a specific user. |

---

## 2. Global Request & Response Formats

### Content Types

- Request bodies must use `Content-Type: application/json`.
- Responses are returned with `Content-Type: application/json` (except `GET /` which returns text).

### Authentication Header

Endpoints requiring authentication must include a valid Better Auth JWT Bearer token:

```http
Authorization: Bearer <jwt_access_token>
```

If the header is missing or malformed, the server responds with:

```json
{ "message": "Unauthorized" }
```

If the token is expired or invalid, the server responds with:

```json
{ "message": "Invalid token" }
```

---

## 3. Detailed Endpoint Specifications

### 1. System Health Check

```http
GET /
```

- **Purpose:** Verifies that the Express server is running and accepting HTTP connections.
- **Handler:** Inline arrow function in `src/app.js`.
- **Authentication:** Not required.
- **Headers:** None required.
- **Request Body:** None.
- **Status Codes:**
  - `200 OK`: Server is healthy.
- **Response Format (`text/plain`):**

  ```text
  DriveFleet Server is running...
  ```

- **Database Operations:** None.
- **Source Files:** `server-a9/src/app.js`

---

### 2. List All Cars

```http
GET /all-cars
```

- **Purpose:** Retrieves vehicle listings from the catalog. Supports optional text search and type filtering.
- **Handler:** `getAllCars` in `src/controllers/carsController.js`.
- **Authentication:** Not required.
- **Query Parameters:**

  | Parameter | Type | Required | Description |
  | --- | --- | --- | --- |
  | `search` | `string` | No | Case-insensitive regex substring search against the car's `Name` field. |
  | `type` | `string` | No | Exact string match against the car's `Type` field (`SUV`, `Sedan`, etc.). |

- **Example Request:**

  ```http
  GET /all-cars?search=Tesla&type=Sedan HTTP/1.1
  Host: localhost:5000
  ```

- **Success Response (`200 OK`):**

  ```json
  [
    {
      "_id": "664f1a2b3c4d5e6f7a8b9c0d",
      "Name": "Tesla Model 3",
      "RentPrice": "120",
      "BookBy": 5,
      "Type": "Sedan",
      "ImgURL": "https://i.ibb.co/sample/tesla-model-3.jpg",
      "Capacity": "5",
      "PickupLocation": "Dhaka",
      "Description": "High-efficiency electric sedan with premium interior.",
      "Status": "Available",
      "userId": "user_abc123xyz",
      "UserListedCar": true
    }
  ]
  ```

- **Error Response (`404 Not Found`):**
  Returned if an exception occurs during query execution:

  ```json
  { "error": "Failed to fetch cars data" }
  ```

- **Database Operations:** `carsCollection.find(query).toArray()` on `drive-fleet.all-cars`.
- **Source Files:** `src/routes/carsRoutes.js`, `src/controllers/carsController.js`

---

### 3. Add a Car

```http
POST /all-cars
```

- **Purpose:** Creates a new vehicle listing in the database.
- **Handler:** `addCar` in `src/controllers/carsController.js`.
- **Authentication:** **Required** (`authMiddleware`).
- **Required Headers:**
  - `Content-Type: application/json`
  - `Authorization: Bearer <jwt_access_token>`
- **Request Body Fields:**

  | Field | Type | Required | Description |
  | --- | --- | --- | --- |
  | `Name` | `string` | Yes | Vehicle model and brand name. |
  | `RentPrice` | `string` \| `number` | Yes | Daily rental rate in USD (submitted as string from client form). |
  | `BookBy` | `number` | Yes | Initial booking count; initialized to `0`. |
  | `Type` | `string` | Yes | Vehicle classification (`SUV`, `Sedan`, `Hatchback`, `Luxury`, `Sports`). |
  | `ImgURL` | `string` | Yes | Hosted URL from ImgBB. |
  | `Capacity` | `string` \| `number` | Yes | Seat capacity (submitted as string from client form). |
  | `PickupLocation` | `string` | Yes | City or pickup depot location. |
  | `Description` | `string` | Yes | Detailed vehicle notes. |
  | `Status` | `string` | Yes | Availability indicator (`Available` or `Unavailable`). |
  | `userId` | `string` | Yes | Better Auth user identifier of the listing creator. |
  | `UserListedCar` | `boolean` | Yes | Set to `true` for user-contributed listings. |

- **Example Request:**

  ```json
  {
    "Name": "BMW X5",
    "RentPrice": "200",
    "BookBy": 0,
    "Type": "SUV",
    "ImgURL": "https://i.ibb.co/sample/bmw-x5.jpg",
    "Capacity": "7",
    "PickupLocation": "Chittagong",
    "Description": "Luxury SUV equipped with executive seating and all-wheel drive.",
    "Status": "Available",
    "userId": "user_abc123xyz",
    "UserListedCar": true
  }
  ```

- **Success Response (`200 OK`):**

  ```json
  {
    "acknowledged": true,
    "insertedId": "664f1a2b3c4d5e6f7a8b9c0d"
  }
  ```

- **Error Responses:**
  - `401 Unauthorized`: Missing or malformed Authorization header.
  - `403 Forbidden`: Invalid or expired JWT token.
- **Database Operations:** `carsCollection.insertOne(req.body)` on `drive-fleet.all-cars`.
- **Source Files:** `src/routes/carsRoutes.js`, `src/middleware/auth.js`, `src/controllers/carsController.js`

---

### 4. List Available Cars

```http
GET /available-cars
```

- **Purpose:** Fetches up to 6 available vehicles to populate the landing page showcase section.
- **Handler:** `getAvailableCars` in `src/controllers/carsController.js`.
- **Authentication:** Not required.
- **Query Parameters:** None.
- **Success Response (`200 OK`):**
  Array of up to 6 car objects matching `Status: "Available"`.

  ```json
  [
    {
      "_id": "664f1a2b3c4d5e6f7a8b9c0d",
      "Name": "Hyundai Tucson",
      "RentPrice": "85",
      "BookBy": 2,
      "Type": "SUV",
      "ImgURL": "https://i.ibb.co/sample/tucson.jpg",
      "Capacity": "5",
      "PickupLocation": "Dhaka",
      "Description": "Reliable crossover SUV for family trips.",
      "Status": "Available"
    }
  ]
  ```

- **Database Operations:** `carsCollection.find({ Status: "Available" }).limit(6).toArray()` on `drive-fleet.all-cars`.
- **Source Files:** `src/routes/carsRoutes.js`, `src/controllers/carsController.js`

---

### 5. Get Car by ID

```http
GET /all-cars/:id
```

- **Purpose:** Retrieves complete specification and rental details for a single vehicle.
- **Handler:** `getCarById` in `src/controllers/carsController.js`.
- **Authentication:** Not required.
- **URL Parameters:**

  | Parameter | Type | Required | Description |
  |---|---|---|---|
  | `id` | `string` | Yes | 24-character hexadecimal MongoDB `ObjectId`. |

- **Success Response (`200 OK`):**
  Returns the matching vehicle object, or `null` if no match is found:

  ```json
  {
    "_id": "664f1a2b3c4d5e6f7a8b9c0d",
    "Name": "Tesla Model 3",
    "RentPrice": "120",
    "BookBy": 5,
    "Type": "Sedan",
    "ImgURL": "https://i.ibb.co/sample/tesla-model-3.jpg",
    "Capacity": "5",
    "PickupLocation": "Dhaka",
    "Description": "High-efficiency electric sedan with premium interior.",
    "Status": "Available",
    "userId": "user_abc123xyz",
    "UserListedCar": true
  }
  ```

- **Database Operations:** `carsCollection.findOne({ _id: new ObjectId(id) })` on `drive-fleet.all-cars`.
- **Source Files:** `src/routes/carsRoutes.js`, `src/controllers/carsController.js`

---

### 6. Get Cars Added by User

```http
GET /added-cars/:userId
```

- **Purpose:** Fetches all vehicle listings created by a specific host user.
- **Handler:** `getAddedCarsByUser` in `src/controllers/carsController.js`.
- **Authentication:** **Required** (`authMiddleware`).
- **URL Parameters:**

  | Parameter | Type | Required | Description |
  |---|---|---|---|
  | `userId` | `string` | Yes | Better Auth user identifier. |

- **Required Headers:**
  - `Authorization: Bearer <jwt_access_token>`
- **Success Response (`200 OK`):**

  ```json
  [
    {
      "_id": "664f1a2b3c4d5e6f7a8b9c0d",
      "Name": "BMW X5",
      "RentPrice": "200",
      "BookBy": 0,
      "Type": "SUV",
      "ImgURL": "https://i.ibb.co/sample/bmw-x5.jpg",
      "Capacity": "7",
      "PickupLocation": "Chittagong",
      "Description": "Luxury SUV equipped with executive seating and all-wheel drive.",
      "Status": "Available",
      "userId": "user_abc123xyz",
      "UserListedCar": true
    }
  ]
  ```

- **Error Responses:**
  - `401 Unauthorized`: Missing Bearer token.
  - `403 Forbidden`: Invalid or expired JWT.
- **Database Operations:** `carsCollection.find({ userId: userId }).toArray()` on `drive-fleet.all-cars`.
- **Source Files:** `src/routes/carsRoutes.js`, `src/middleware/auth.js`, `src/controllers/carsController.js`

---

### 7. Delete a Car

```http
DELETE /all-cars/:id
```

- **Purpose:** Permanently deletes a vehicle listing from the database.
- **Handler:** `deleteCar` in `src/controllers/carsController.js`.
- **Authentication:** None attached to route.
- **URL Parameters:**

  | Parameter | Type | Required | Description |
  |---|---|---|---|
  | `id` | `string` | Yes | 24-character hexadecimal MongoDB `ObjectId`. |

- **Success Response (`200 OK`):**

  ```json
  {
    "acknowledged": true,
    "deletedCount": 1
  }
  ```

- **Database Operations:** `carsCollection.deleteOne({ _id: new ObjectId(id) })` on `drive-fleet.all-cars`.
- **Source Files:** `src/routes/carsRoutes.js`, `src/controllers/carsController.js`

---

### 8. Update a Car

```http
PATCH /all-cars/:carId
```

- **Purpose:** Partially updates an existing vehicle's fields using `$set`.
- **Handler:** `updateCar` in `src/controllers/carsController.js`.
- **Authentication:** None attached to route.
- **URL Parameters:**

  | Parameter | Type | Required | Description |
  |---|---|---|---|
  | `carId` | `string` | Yes | 24-character hexadecimal MongoDB `ObjectId`. |

- **Request Body Fields (Any subset):**

  ```json
  {
    "RentPrice": "180",
    "Type": "SUV",
    "ImgURL": "https://i.ibb.co/sample/bmw-updated.jpg",
    "PickupLocation": "Sylhet",
    "Description": "Updated rental terms and pickup points.",
    "Status": "Unavailable"
  }
  ```

- **Success Response (`200 OK`):**

  ```json
  {
    "acknowledged": true,
    "matchedCount": 1,
    "modifiedCount": 1,
    "upsertedId": null
  }
  ```

- **Database Operations:** `carsCollection.updateOne({ _id: new ObjectId(carId) }, { $set: carData })` on `drive-fleet.all-cars`.
- **Source Files:** `src/routes/carsRoutes.js`, `src/controllers/carsController.js`

---

### 9. Create a Booking

```http
POST /all-bookings
```

- **Purpose:** Records a user reservation and atomically increments the associated vehicle's `BookBy` counter.
- **Handler:** `addBooking` in `src/controllers/bookingsController.js`.
- **Authentication:** None attached to route (client provides `userId` in body).
- **Required Headers:**
  - `Content-Type: application/json`
- **Request Body Fields:**

  | Field | Type | Required | Description |
  | --- | --- | --- | --- |
  | `CarName` | `string` | Yes | Name of the vehicle at time of booking. |
  | `TotalPrice` | `string` \| `number` | Yes | Daily rate recorded at time of booking. |
  | `BookingDate` | `string` (ISO 8601) | Yes | Serialized timestamp (`new Date()`). |
  | `CarId` | `string` | Yes | String representation of vehicle's `_id`. |
  | `userId` | `string` | Yes | Better Auth user ID of the reserving customer. |
  | `DriverNeeded` | `string` | Yes | `"Yes"` or `"No"`. |
  | `SpecialNote` | `string` | Yes | Free-form special instructions from the user. |

- **Example Request:**

  ```json
  {
    "CarName": "Tesla Model 3",
    "TotalPrice": "120",
    "BookingDate": "2026-10-19T06:00:00.000Z",
    "CarId": "664f1a2b3c4d5e6f7a8b9c0d",
    "userId": "user_abc123xyz",
    "DriverNeeded": "No",
    "SpecialNote": "Please deliver with battery charged to 90%."
  }
  ```

- **Success Response (`200 OK`):**

  ```json
  {
    "acknowledged": true,
    "insertedId": "664f9z8y7x6w5v4u3t2s1r0q"
  }
  ```

- **Database Operations:**
  1. `bookingsCollection.insertOne(Data)` on `drive-fleet.drive-fleet-bookings`.
  2. `carsCollection.updateOne({ _id: new ObjectId(Data.CarId) }, { $inc: { BookBy: +1 } })` on `drive-fleet.all-cars`.
- **Source Files:** `src/routes/bookingsRoutes.js`, `src/controllers/bookingsController.js`

---

### 10. Get Bookings by User

```http
GET /all-bookings/:userId
```

- **Purpose:** Retrieves all reservation records submitted by a specific user.
- **Handler:** `getBookingsByUser` in `src/controllers/bookingsController.js`.
- **Authentication:** **Required** (`authMiddleware`).
- **URL Parameters:**

  | Parameter | Type | Required | Description |
  |---|---|---|---|
  | `userId` | `string` | Yes | Better Auth user identifier. |

- **Required Headers:**
  - `Authorization: Bearer <jwt_access_token>`
- **Success Response (`200 OK`):**

  ```json
  [
    {
      "_id": "664f9z8y7x6w5v4u3t2s1r0q",
      "CarName": "Tesla Model 3",
      "TotalPrice": "120",
      "BookingDate": "2026-10-19T06:00:00.000Z",
      "CarId": "664f1a2b3c4d5e6f7a8b9c0d",
      "userId": "user_abc123xyz",
      "DriverNeeded": "No",
      "SpecialNote": "Please deliver with battery charged to 90%."
    }
  ]
  ```

- **Error Responses:**
  - `401 Unauthorized`: Missing Bearer token.
  - `403 Forbidden`: Invalid or expired JWT.
- **Database Operations:** `bookingsCollection.find({ userId: userId }).toArray()` on `drive-fleet.drive-fleet-bookings`.
- **Source Files:** `src/routes/bookingsRoutes.js`, `src/middleware/auth.js`, `src/controllers/bookingsController.js`

For details on how frontend workflows interact with these endpoints, see [Integration Workflows](./integration-workflows.md).
