# Data Models

This document details the MongoDB database architecture for **DriveFleet**, documenting the physical database separation, collection schemas, document field types, logical relationships, and query patterns across **MongoDB Atlas**.

---

## 1. Database and Collection Architecture

DriveFleet separates application domain records from authentication identities across two logical databases on the same MongoDB cluster:

```
MongoDB Atlas Cluster
│
├── Database: "drive-fleet" (Application Data)
│   ├── Collection: "all-cars"
│   └── Collection: "drive-fleet-bookings"
│
└── Database: "drive-fleet-auth" (Better Auth Managed)
    ├── Collection: "user"
    ├── Collection: "session"
    └── Collection: "account"
```

| Database | Collection Name | Managed By | Purpose |
| --- | --- | --- | --- |
| `drive-fleet` | `all-cars` | Backend Code (`carsController.js`) | Stores all rental vehicle records, pricing, specifications, and availability. |
| `drive-fleet` | `drive-fleet-bookings` | Backend Code (`bookingsController.js`) | Stores completed vehicle reservations, customer preferences, and notes. |
| `drive-fleet-auth` | `user` | Better Auth MongoDB Adapter | Stores registered user profile records (name, email, image, credentials). |
| `drive-fleet-auth` | `session` | Better Auth MongoDB Adapter | Stores active session tokens and expiration timestamps. |
| `drive-fleet-auth` | `account` | Better Auth MongoDB Adapter | Stores linked OAuth accounts (Google Cloud identity records). |

---

## 2. Entity Relationship Overview

The following diagram represents the logical relationships maintained across collections through application-level conventions:

```mermaid
erDiagram
    USER ||--o{ CAR : "lists / hosts"
    USER ||--o{ BOOKING : "reserves"
    CAR ||--o{ BOOKING : "is booked in"

    USER {
        string id PK "Better Auth User Identifier"
        string name "Full Name"
        string email "Email Address (Unique)"
        string image "ImgBB Profile Photo URL"
        boolean emailVerified "Email Verification State"
        date createdAt "Account Creation Timestamp"
        date updatedAt "Account Update Timestamp"
    }

    CAR {
        ObjectId _id PK "MongoDB Document Identifier"
        string Name "Vehicle Model Name"
        string RentPrice "Daily Rate (String representation)"
        number BookBy "Lifetime Booking Counter"
        string Type "Category (SUV, Sedan, etc.)"
        string ImgURL "Hosted ImgBB Vehicle Image URL"
        string Capacity "Seat Capacity (String representation)"
        string PickupLocation "City / Depot Location"
        string Description "Detailed Vehicle Overview"
        string Status "Available / Unavailable"
        string userId FK "Host User ID (Conditional)"
        boolean UserListedCar "Flag for User Submissions (Conditional)"
    }

    BOOKING {
        ObjectId _id PK "MongoDB Document Identifier"
        string CarName "Denormalized Vehicle Name"
        string TotalPrice "Denormalized Daily Rental Rate"
        string BookingDate "ISO 8601 Timestamp"
        string CarId FK "String reference to CAR _id"
        string userId FK "Customer User ID"
        string DriverNeeded "Yes / No Preference"
        string SpecialNote "Special Instructions / Notes"
    }
```

> **Enforcement Note:** MongoDB foreign key constraints, cascading deletes, and database-level schema validations are **not enforced at the database layer**. Relationships are maintained purely via application logic.

---

## 3. Detailed Collection Schemas

### 3.1 Collection: `all-cars` (Database: `drive-fleet`)

Stores both pre-seeded platform vehicles and user-listed rental cars.

| Field | Stored Type | Required | Description & Constraints |
| --- | --- | --- | --- |
| `_id` | `ObjectId` | **Auto** | Primary key generated automatically by MongoDB upon document insertion. |
| `Name` | `string` | **Yes** | Vehicle brand and model (e.g., `"Tesla Model 3"`, `"BMW X5"`). Max 35 chars in form. |
| `RentPrice` | `string` | **Yes** | Daily rental fee in USD. Stored as a string from form input (e.g., `"120"`). |
| `BookBy` | `number` | **Yes** | Integer counter tracking total reservations. Initialized to `0`, incremented via `$inc`. |
| `Type` | `string` | **Yes** | Vehicle category: `"SUV"`, `"Sedan"`, `"Hatchback"`, `"Luxury"`, or `"Sports"`. |
| `ImgURL` | `string` | **Yes** | Hosted HTTPS image URL from ImgBB. |
| `Capacity` | `string` | **Yes** | Passenger seating capacity. Stored as a string (e.g., `"5"`, `"7"`). |
| `PickupLocation` | `string` | **Yes** | Location for vehicle collection (e.g., `"Dhaka"`, `"Chittagong"`). Max 50 chars. |
| `Description` | `string` | **Yes** | Descriptive overview of the vehicle. Max 170 characters in form. |
| `Status` | `string` | **Yes** | Operational status: `"Available"` or `"Unavailable"`. |
| `userId` | `string` | *Conditional* | Better Auth user identifier of the host who added the car. Present on user-listed cars. |
| `UserListedCar` | `boolean` | *Conditional* | Set to `true` on vehicles submitted via `/add-car`. Absent on pre-seeded inventory. |

#### Representative `all-cars` Document

```json
{
  "_id": { "$oid": "664f1a2b3c4d5e6f7a8b9c0d" },
  "Name": "BMW X5",
  "RentPrice": "200",
  "BookBy": 3,
  "Type": "SUV",
  "ImgURL": "https://i.ibb.co/sample/bmw-x5.jpg",
  "Capacity": "7",
  "PickupLocation": "Chittagong",
  "Description": "Executive luxury SUV with panoramic sunroof and heated seats.",
  "Status": "Available",
  "userId": "user_abc123xyz",
  "UserListedCar": true
}
```

---

### 3.2 Collection: `drive-fleet-bookings` (Database: `drive-fleet`)

Stores confirmed customer reservations created via `<BookNowButton />`.

| Field | Stored Type | Required | Description & Constraints |
| --- | --- | --- | --- |
| `_id` | `ObjectId` | **Auto** | Primary key generated automatically by MongoDB upon insertion. |
| `CarName` | `string` | **Yes** | Denormalized vehicle model name captured at reservation time. |
| `TotalPrice` | `string` | **Yes** | Denormalized daily rental price captured at reservation time. |
| `BookingDate` | `string` (ISO 8601) | **Yes** | Timestamp generated via `new Date()` and serialized as an ISO string. |
| `CarId` | `string` | **Yes** | The 24-character string representation of the reserved car's `_id`. |
| `userId` | `string` | **Yes** | Better Auth user identifier of the reserving customer. |
| `DriverNeeded` | `string` | **Yes** | Customer driver selection: `"Yes"` or `"No"`. |
| `SpecialNote` | `string` | **Yes** | Free-text instructions or requests submitted by the customer. |

#### Representative `drive-fleet-bookings` Document

```json
{
  "_id": { "$oid": "664f9z8y7x6w5v4u3t2s1r0q" },
  "CarName": "BMW X5",
  "TotalPrice": "200",
  "BookingDate": "2026-10-19T06:30:00.000Z",
  "CarId": "664f1a2b3c4d5e6f7a8b9c0d",
  "userId": "user_abc123xyz",
  "DriverNeeded": "No",
  "SpecialNote": "Please have vehicle prepared by 9:00 AM."
}
```

#### Denormalization Architectural Rationale

- **Point-in-Time Capture:** Car name and rental rate are copied into the booking document. If the host subsequently modifies the car's title or rate via `PATCH /all-cars/:carId`, the historical booking record remains unchanged.
- **Reference as String:** Note that `CarId` is stored as a plain string rather than an `ObjectId`. When incrementing `BookBy`, the controller explicitly wraps it in `new ObjectId(Data.CarId)`.

---

### 3.3 Auth Collections (Database: `drive-fleet-auth`)

Managed by Better Auth's official MongoDB adapter (`@better-auth/mongo-adapter`):

#### 1. `user` Collection

- `id` (`string`): Primary user ID (referenced as `userId` across application collections).
- `name` (`string`): Full name.
- `email` (`string`): Unique user email.
- `emailVerified` (`boolean`): Email validation status.
- `image` (`string`): Profile image URL hosted on ImgBB.
- `createdAt` (`Date`): Document creation timestamp.
- `updatedAt` (`Date`): Last modification timestamp.

#### 2. `session` Collection

- `id` (`string`): Session ID.
- `userId` (`string`): Foreign reference to `user.id`.
- `expiresAt` (`Date`): Expiration timestamp (5 days from creation).
- `token` (`string`): Cryptographic session token.
- `createdAt` (`Date`): Session start timestamp.
- `updatedAt` (`Date`): Session refresh timestamp.

#### 3. `account` Collection

- `id` (`string`): Record ID.
- `userId` (`string`): Foreign reference to `user.id`.
- `providerId` (`string`): OAuth provider key (e.g., `"google"`).
- `accountId` (`string`): User ID assigned by the OAuth provider.
- `accessToken` (`string`): Provider access token.
- `refreshToken` (`string`): Provider refresh token (if issued).
- `createdAt` / `updatedAt` (`Date`): Timestamps.

---

## 4. Query Patterns and Indexing Analysis

### Verified Query Operations

| Target Collection | Query Pattern | Controller / Method |
| --- | --- | --- |
| `all-cars` | `find({ Name: { $regex, $options: "i" }, Type })` | `getAllCars` |
| `all-cars` | `find({ Status: "Available" }).limit(6)` | `getAvailableCars` |
| `all-cars` | `findOne({ _id: new ObjectId(id) })` | `getCarById` |
| `all-cars` | `find({ userId: userId })` | `getAddedCarsByUser` |
| `all-cars` | `deleteOne({ _id: new ObjectId(id) })` | `deleteCar` |
| `all-cars` | `updateOne({ _id: new ObjectId(carId) }, { $set })` | `updateCar` |
| `all-cars` | `updateOne({ _id: new ObjectId(CarId) }, { $inc: { BookBy: 1 } })` | `addBooking` |
| `drive-fleet-bookings` | `insertOne(Data)` | `addBooking` |
| `drive-fleet-bookings` | `find({ userId: userId })` | `getBookingsByUser` |

### Recommended Production Indexes

The codebase does not programmatically create indexes on startup beyond MongoDB's default `_id` index. For optimal production performance under scale, the following compound or single-field indexes are recommended:

| Collection | Recommended Index | Query Benefited |
| --- | --- | --- |
| `all-cars` | `{ Status: 1 }` | `GET /available-cars` |
| `all-cars` | `{ userId: 1 }` | `GET /added-cars/:userId` |
| `all-cars` | `{ Name: "text" }` | Replaces full-collection regex scans in `GET /all-cars?search=` |
| `all-cars` | `{ Type: 1 }` | `GET /all-cars?type=` |
| `drive-fleet-bookings` | `{ userId: 1, BookingDate: -1 }` | `GET /all-bookings/:userId` (sorted by date) |

For third-party storage details, see [External Services](./external-services.md).
