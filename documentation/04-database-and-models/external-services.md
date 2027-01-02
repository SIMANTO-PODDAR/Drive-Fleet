# External Services

This document details all third-party external services integrated into the **DriveFleet** application, covering image hosting, social authentication, external image rendering configurations, and verified error-handling behaviors.

---

## 1. External Services Summary

| Service | Purpose | Integration Location | Primary Environment Configuration |
| --- | --- | --- | --- |
| **ImgBB Cloud Storage** | User profile and vehicle photo hosting | Frontend Client (`AddCarPage`, `UpdateAddedCar`, `RegistrationPage`) | `NEXT_PUBLIC_IMAGE_UPLOAD_API` |
| **Google Cloud Identity** | Federated OAuth 2.0 social sign-in | Next.js Server & Client (`src/lib/auth.js`, `GoogleLoginButton.jsx`) | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` |
| **External Image Hosts** | Display of external vehicle images & review avatars | Next.js Engine (`next.config.mjs`) | `images.remotePatterns` configuration |

---

## 2. ImgBB Image Hosting Integration

DriveFleet delegates media storage to **ImgBB**, an external image hosting REST API. This architecture eliminates the need for multipart file handling on the Express backend and offloads binary asset storage from MongoDB Atlas.

### 2.1 Upload Endpoint and Request Contract

- **Endpoint URL:** `https://api.imgbb.com/1/upload`
- **HTTP Method:** `POST`
- **Query Parameter:** `key=${process.env.NEXT_PUBLIC_IMAGE_UPLOAD_API}`
- **Request Format:** `multipart/form-data`
- **Payload Field:** `image` containing the raw `File` binary.

### 2.2 Client-Side Validation Rules

Before initiating an upload request, the frontend performs client-side validation:

1. **MIME Type Validation:**

   ```javascript
   if (!file.type.startsWith("image/")) {
       toast.error("Please select a valid image file.");
       return;
   }
   ```

2. **File Size Enforcement:**

   ```javascript
   if (file.size > 5 * 1024 * 1024) {
       toast.error("Image size must be less than 5MB.");
       return;
   }
   ```

   Accepts standard raster formats (`PNG`, `JPG`, `WEBP`) up to a maximum limit of **5 MB** (5,242,880 bytes).

### 2.3 Response Handling and State Binding

```javascript
const formData = new FormData();
formData.append("image", file);

const response = await fetch(
    `https://api.imgbb.com/1/upload?key=${process.env.NEXT_PUBLIC_IMAGE_UPLOAD_API}`,
    {
        method: "POST",
        body: formData,
    }
);

const resData = await response.json();

if (resData.success && resData.data?.url) {
    setImageUrl(resData.data.url);
    toast.success("Image uploaded successfully!", { id: loadingToast });
} else {
    toast.error(resData.error?.message || "Failed to upload image.", { id: loadingToast });
}
```

The resulting `resData.data.url` (a public HTTPS link) is saved to component state and subsequently transmitted to the backend as `ImgURL` (for vehicles) or to Better Auth as `image` (for user profiles).

### 2.4 Implementing Source Files

- `src/app/(pages)/add-car/page.jsx`: Handles drag-and-drop and file input for new vehicle listings.
- `src/Components/UpdateAddedCar.jsx`: Supports image replacement for existing host listings.
- `src/app/(safety)/registration/page.jsx`: Requires user avatar upload prior to account creation.

---

## 3. Google OAuth 2.0 Integration

DriveFleet integrates Google Cloud Identity to provide one-click sign-in and account registration.

### 3.1 Architecture and Provider Configuration

Google OAuth is managed directly by Better Auth's social provider subsystem in `src/lib/auth.js`:

```javascript
socialProviders: {
    google: {
        clientId: process.env.GOOGLE_CLIENT_ID,
        clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    },
}
```

- **Client ID (`GOOGLE_CLIENT_ID`):** Identifies the application in Google Cloud Console.
- **Client Secret (`GOOGLE_CLIENT_SECRET`):** Authenticates the server-side token exchange.
- **Callback Path:** Better Auth handles the incoming authorization code at:

  ```text
  {BETTER_AUTH_URL}/api/auth/callback/google
  ```

### 3.2 Frontend UI Integration (`src/Components/GoogleLoginButton.jsx`)

The social sign-in button triggers the OAuth flow via the Better Auth client:

```javascript
import { authClient } from "@/lib/auth-client";

const GoogleLoginButton = ({ BtnFor }) => {
    return (
        <button
            onClick={() => authClient.signIn.social({ provider: "google" })}
            className="btn btn-outline w-full rounded-2xl flex items-center justify-center gap-2"
        >
            <FcGoogle className="text-xl" />
            <span>{BtnFor} with Google</span>
        </button>
    );
};
```

- The `BtnFor` prop accepts `"Login"` or `"Register"` to adapt the button label.
- Underneath, both actions trigger `authClient.signIn.social({ provider: "google" })`.

### 3.3 Database Synchronization

When a user signs in via Google:

1. Better Auth queries Google's userinfo endpoint for profile data (name, email, avatar).
2. Creates or locates the corresponding record in `drive-fleet-auth.user`.
3. Records OAuth provider metadata and tokens in `drive-fleet-auth.account`.
4. Establishes the authenticated session cookie.

---

## 4. External Image Hosting and Next.js Configuration

Because vehicle photos and customer avatars are hosted externally on ImgBB and other remote CDNs, Next.js requires explicit remote pattern configuration to permit optimized asset rendering.

### 4.1 Next.js Remote Patterns (`next.config.mjs`)

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactCompiler: true,
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "***",
      },
    ]
  }
};

export default nextConfig;
```

- **Wildcard Host Pattern:** Configured with `hostname: "***"`, allowing Next.js image components to load remote assets over HTTPS from any host without domain whitelisting restrictions.

### 4.2 Application Rendering Patterns

While `next.config.mjs` configures remote pattern support, component source inspection verifies that the application primarily renders images using standard HTML `<img>` elements:

- `CarCard.jsx`: Standard `<img>` tag with object-cover styling.
- `explore-cars/[id]/page.jsx`: Standard `<img>` tag for the hero vehicle display.
- `MyAddedCarsCard.jsx`: Standard `<img>` tag with hover-zoom transitions.
- `Navbar.jsx`: Standard `<img>` tag displaying the user's avatar.
- `Reviews.jsx`: Standard `<img>` tags for reviewer avatars from external sources.

---

## 5. Failure Handling and Network Resilience

| Integration | Failure Mode | Verified Handling Behavior |
| --- | --- | --- |
| **ImgBB Upload** | Invalid file type | Client-side rejection; shows `toast.error("Please select a valid image file.")`. |
| **ImgBB Upload** | File size > 5 MB | Client-side rejection; shows `toast.error("Image size must be less than 5MB.")`. |
| **ImgBB Upload** | Network or API error | Caught in `try/catch`; shows `toast.error(resData.error?.message \|\| "Failed to upload image.")`. Form submission remains locked. |
| **Google OAuth** | User cancels consent | Better Auth redirects back to the login page; session remains unestablished. |
| **Google OAuth** | Invalid credentials | Better Auth throws an authentication error logged on the Next.js server. |
| **Remote Images** | Image not found (404) | Browser falls back to standard empty image box; `<BookNowButton />` provides an icon fallback when `car.ImgURL` is falsy. |

For environment variable configuration guidelines, see [Environment Configuration](../05-operations-and-setup/environment-configuration.md).
