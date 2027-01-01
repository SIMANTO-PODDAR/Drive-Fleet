# Integration Workflows

This document details the end-to-end integration workflows that connect user interactions in the **Next.js frontend** (`Drive-Fleet/`) to the **Express backend** (`server-a9/`), external cloud services, and **MongoDB Atlas**.

---

## 1. Workflows Overview

| Workflow | Initiator | Frontend Target | Backend Endpoint | External Service |
| --- | --- | --- | --- | --- |
| **[1. Vehicle Discovery & Search](#1-vehicle-discovery-and-filtering-workflow)** | Visitor | `/explore-cars` (`SearchFilter.jsx`) | `GET /all-cars` | None |
| **[2. Vehicle Details Retrieval](#2-vehicle-details-retrieval-workflow)** | Visitor | `/explore-cars/:id` | `GET /all-cars/:id` | None |
| **[3. Vehicle Image Upload](#3-vehicle-image-upload-to-imgbb)** | Host User | `AddCarPage.jsx` / `UpdateAddedCar.jsx` | None | ImgBB Upload API |
| **[4. Vehicle Creation](#4-vehicle-creation-listing-workflow)** | Host User | `/add-car` (`AddCarPage.jsx`) | `POST /all-cars` | ImgBB API |
| **[5. Vehicle Update](#5-vehicle-update-workflow)** | Host User | `UpdateAddedCar.jsx` (Modal) | `PATCH /all-cars/:carId` | Optional ImgBB |
| **[6. Vehicle Deletion](#6-vehicle-deletion-workflow)** | Host User | `DeleteAddedCar.jsx` (AlertDialog) | `DELETE /all-cars/:id` | None |
| **[7. Vehicle Reservation](#7-vehicle-reservation-booking-workflow)** | Customer | `BookNowButton.jsx` (Modal) | `POST /all-bookings` | None |
| **[8. Customer Bookings Dashboard](#8-customer-bookings-retrieval-workflow)** | Customer | `/my-bookings` (`my-bookings/page.jsx`) | `GET /all-bookings/:userId` | None |
| **[9. Host Listings Dashboard](#9-host-listings-retrieval-workflow)** | Host User | `/my-added-cars` (`my-added-cars/page.jsx`) | `GET /added-cars/:userId` | None |

---

## 2. Detailed Workflow Specifications

### 1. Vehicle Discovery and Filtering Workflow

1. **User Action:** A visitor navigates to `/explore-cars` or enters terms into the search bar or category dropdown in `<SearchFilter />`.
2. **Component Execution:** `SearchFilter.jsx` catches form events and invokes `router.push('/explore-cars?search=...&type=...', { scroll: false })`.
3. **Data Collection:** `ExploreCarsPage` (`explore-cars/page.jsx`) extracts `search` and `type` from `searchParams`.
4. **API Call:** The Next.js Server Component initiates an HTTP fetch:

   ```http
   GET /all-cars?search=<search>&type=<type>
   ```

5. **Backend Processing:** `carsRoutes.js` dispatches to `carsController.getAllCars`. The controller constructs a `$regex` query for `Name` and an exact match for `Type`.
6. **Database Read:** Queries collection `drive-fleet.all-cars`.
7. **UI Update:** The Server Component streams the rendered HTML grid of `<CarCard />` components. If empty, a "No cars found matching your criteria" panel renders.

---

### 2. Vehicle Details Retrieval Workflow

1. **User Action:** A visitor clicks "Details" on any `<CarCard />` or navigates directly to `/explore-cars/:id`.
2. **Component Execution:** `CarDetailsPage` (`explore-cars/[id]/page.jsx`) resolves `params.id`.
3. **API Call:** Server-side fetch:

   ```http
   GET /all-cars/<id>
   ```

4. **Backend Processing:** `carsController.getCarById` wraps `id` in `new ObjectId(id)` and calls `carsCollection.findOne()`.
5. **UI Update:** The page renders the hero vehicle photo, specification badges (Type, Capacity, Booked By count, Status), description, and mounts `<BookNowButton car={car} />`.

---

### 3. Vehicle Image Upload to ImgBB

```mermaid
sequenceDiagram
    autonumber
    actor Host as Host User
    participant Form as AddCarPage.jsx
    participant ImgBB as api.imgbb.com

    Host->>Form: Drops or selects image file
    Form->>Form: Validate file.type == 'image/*' && file.size <= 5MB
    Form->>Form: Set isUploading = true, toast.loading()
    Form->>ImgBB: POST /1/upload?key=NEXT_PUBLIC_IMAGE_UPLOAD_API (FormData)
    ImgBB-->>Form: 200 OK (data.url)
    Form->>Form: Set imageUrl = resData.data.url
    Form->>Form: Set isUploading = false, toast.success()
    Form-->>Host: Render Green Ready Preview
```

1. **User Action:** The host drops an image onto the dropzone in `AddCarPage.jsx` or `UpdateAddedCar.jsx`.
2. **Client Validation:**
   - File MIME type must start with `image/`.
   - File size must not exceed 5 MB (`5 * 1024 * 1024` bytes).
3. **External Upload:** Dispatches an HTTP `multipart/form-data` POST to ImgBB:

   ```http
   POST https://api.imgbb.com/1/upload?key=<NEXT_PUBLIC_IMAGE_UPLOAD_API>
   ```

4. **Result Handling:** Extracts `resData.data.url`, populates local state `imageUrl`, and displays a "Ready" badge.

---

### 4. Vehicle Creation (Listing) Workflow

```mermaid
sequenceDiagram
    autonumber
    actor Host as Host User
    participant AddCar as AddCarPage.jsx (Client)
    participant AuthClient as authClient.token()
    participant Backend as Express API (server-a9)
    participant AuthMW as authMiddleware
    participant JWKS as /api/auth/jwks
    participant DB as MongoDB Atlas

    Host->>AddCar: Submits listing form
    AddCar->>AddCar: Validate imageUrl exists
    AddCar->>AuthClient: await authClient.token()
    AuthClient-->>AddCar: { token: "<jwt_access_token>" }
    AddCar->>Backend: POST /all-cars (Bearer <token>, carData JSON)
    Backend->>AuthMW: Intercept Authorization Header
    AuthMW->>JWKS: Fetch / Verify against public JWKS
    JWKS-->>AuthMW: Valid Key Set
    AuthMW->>Backend: Proceed to addCar controller
    Backend->>DB: carsCollection.insertOne(carData)
    DB-->>Backend: { acknowledged: true, insertedId: "..." }
    Backend-->>AddCar: HTTP 200 OK
    AddCar->>AddCar: toast.success('Car added successfully!')
    AddCar-->>Host: setTimeout 1500ms -> router.push('/my-added-cars')
```

1. **User Action:** Host fills the form in `AddCarPage.jsx` (Car Name, Rent Price, Type, Capacity, Location, Description, Status) and clicks "Add Car".
2. **Client Data Assembly:**
   - Sets `BookBy: 0`.
   - Sets `userId: user?.id`.
   - Sets `UserListedCar: true`.
3. **Token Acquisition:** Calls `await authClient.token()` to obtain the current session JWT.
4. **API Call:** Sends `POST /all-cars` with header `authorization: Bearer <userToken>`.
5. **Backend Processing:** `authMiddleware` validates the JWT signature via remote JWKS. `carsController.addCar` executes `carsCollection.insertOne(carData)`.
6. **UI Update:** Upon HTTP 200, shows success toast and redirects to `/my-added-cars` after 1.5 seconds.

---

### 5. Vehicle Update Workflow

1. **User Action:** Host clicks "Update" on `<MyAddedCarsCard />` in the host dashboard.
2. **Modal Invocation:** `<UpdateAddedCar car={car} />` opens a HeroUI modal pre-filled with existing vehicle attributes.
3. **Form Modification:** Host edits price, type, location, status, description, or replaces the photo via ImgBB.
4. **API Call:** On submit:

   ```http
   PATCH /all-cars/<carId>
   Content-Type: application/json

   { "RentPrice": "...", "Type": "...", "ImgURL": "...", ... }
   ```

5. **Backend Processing:** `carsController.updateCar` runs `carsCollection.updateOne({ _id: new ObjectId(carId) }, { $set: carData })`.
6. **UI Update:** On HTTP 200, displays success toast and invokes `window.location.reload()` to refresh the dashboard.

---

### 6. Vehicle Deletion Workflow

1. **User Action:** Host clicks "Delete" on `<MyAddedCarsCard />`.
2. **Modal Confirmation:** `<DeleteAddedCar carId={carId} />` opens a HeroUI `AlertDialog` asking "Delete This Car?".
3. **API Call:** On confirming:

   ```http
   DELETE /all-cars/<carId>
   ```

4. **Backend Processing:** `carsController.deleteCar` executes `carsCollection.deleteOne({ _id: new ObjectId(carId) })`.
5. **UI Update:** Displays success toast and triggers `window.location.reload()`.

---

### 7. Vehicle Reservation (Booking) Workflow

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Renter
    participant Modal as BookNowButton.jsx
    participant Backend as Express API (server-a9)
    participant DB as MongoDB Atlas

    Customer->>Modal: Clicks "Book Now" on /explore-cars/:id
    Modal-->>Customer: Opens Reservation HeroUI Modal
    Customer->>Modal: Selects Driver Needed (Yes/No), writes Note
    Customer->>Modal: Clicks "Confirm Booking"
    Modal->>Modal: Validate user logged in & car.Status != 'Unavailable'
    Modal->>Backend: POST /all-bookings (JSON payload with CarId, userId, Note)
    Backend->>DB: bookingsCollection.insertOne(Data)
    DB-->>Backend: { insertedId: "..." }
    Backend->>DB: carsCollection.updateOne({ _id: ObjectId(CarId) }, { $inc: { BookBy: 1 } })
    Backend-->>Modal: HTTP 200 OK
    Modal->>Modal: toast.success('Booking successful!')
    Modal-->>Customer: setTimeout 2000ms -> window.location.reload()
```

1. **User Action:** Renter clicks "Book Now" on `/explore-cars/:id`.
2. **Client Validation:**
   - Verifies session exists (`user = session?.user`). If not, displays "Please login and try again."
   - Verifies `car.Status !== "Unavailable"`.
   - Verifies driver radio selection ("Yes" / "No") and special note.
3. **Data Assembly:**

   ```javascript
   const Data = {
       CarName: car.Name,
       TotalPrice: car.RentPrice,
       BookingDate: new Date(),
       CarId: car._id,
       userId: user?.id,
       DriverNeeded: driverValue,
       SpecialNote: event.target.Note.value,
   };
   ```

4. **API Call:** `POST /all-bookings` with JSON body.
5. **Backend Processing:**
   - `bookingsController.addBooking` inserts reservation into `drive-fleet.drive-fleet-bookings`.
   - On success, triggers side-effect: `carsCollection.updateOne({ _id: new ObjectId(Data.CarId) }, { $inc: { BookBy: +1 } })`.
6. **UI Update:** Shows success toast and reloads the page after 2 seconds.

---

### 8. Customer Bookings Retrieval Workflow

1. **User Action:** Renter clicks "My Bookings" in the navbar or navigates to `/my-bookings`.
2. **Server-Side Execution (`my-bookings/page.jsx`):**
   - Retrieves user session via `auth.api.getSession({ headers: await headers() })`.
   - Retrieves user token via `auth.api.getToken({ headers: await headers() })`.
3. **API Call:** Dispatches authenticated server-side request:

   ```http
   GET /all-bookings/<userId>
   Authorization: Bearer <userToken>
   ```

4. **Backend Processing:** `authMiddleware` validates JWT; `bookingsController.getBookingsByUser` queries `bookingsCollection.find({ userId })`.
5. **UI Update:** Renders `<BookingTable bookingData={bookingData} />`. If empty, shows "No Bookings Found" card with a link to `/explore-cars`.

---

### 9. Host Listings Retrieval Workflow

1. **User Action:** Host clicks "My Added Cars" in the navbar or navigates to `/my-added-cars`.
2. **Server-Side Execution (`my-added-cars/page.jsx`):**
   - Resolves `userId` and `userToken` via Better Auth server methods.
3. **API Call:** Dispatches authenticated server-side request:

   ```http
   GET /added-cars/<userId>
   Authorization: Bearer <userToken>
   ```

4. **Backend Processing:** `authMiddleware` validates JWT; `carsController.getAddedCarsByUser` queries `carsCollection.find({ userId })`.
5. **UI Update:** Renders responsive 3-column card grid of `<MyAddedCarsCard />` components with update/delete triggers. If empty, displays an empty-state card with a CTA button to `/add-car`.

For technical endpoint schemas and error codes, see [API Reference](./api-reference.md).
