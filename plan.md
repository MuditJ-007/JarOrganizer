# Base44 Migration Plan

This plan outlines the steps to decouple the "JarOrganizer" application from the proprietary Base44 platform and its subscription-dependent APIs.

## 1. Overview and Dependencies

The application currently depends on Base44 for:

- **Authentication**: Usage of `@base44/sdk` (`base44.auth`).
- **Build System**: Usage of `@base44/vite-plugin` for visual editing and legacy imports.
- **Configuration**: Runtime parameter injection via `app-params.js`.

## 2. Migration Steps

### Step 1: Remove Proprietary Dependencies

Remove the Base44 packages from your project.

```bash
npm uninstall @base44/sdk @base44/vite-plugin
```

### Step 2: Clean Build Configuration

Modify `vite.config.js` to remove the Base44 plugin.

**File:** `vite.config.js`

```javascript
import react from "@vitejs/plugin-react";
import { defineConfig } from "vite";

// https://vite.dev/config/
export default defineConfig({
  logLevel: "error",
  plugins: [react()],
});
```

### Step 3: Replace Authentication System

The current `AuthContext` is tightly coupled to Base44. You need to replace it with a standard provider (e.g., Firebase, Supabase, or a simple local mock for development).

**Action:** Delete the following files:

- `src/api/base44Client.js`
- `src/lib/app-params.js`
- `src/lib/NavigationTracker.jsx` (likely depends on Base44 tracking)

**Action:** Rewrite `src/lib/AuthContext/index.jsx`.

**Example Mock AuthContext (for development):**

```javascript
// src/lib/AuthContext/index.jsx
import React, { createContext, useState, useContext } from "react";

const AuthContext = createContext();

export const AuthProvider = ({ children }) => {
  // Default to authenticated for dev, or null for unauthenticated
  const [user, setUser] = useState({ id: "dev-user", name: "Developer" });
  const [isAuthenticated, setIsAuthenticated] = useState(true);

  const logout = () => {
    setUser(null);
    setIsAuthenticated(false);
  };

  const navigateToLogin = () => {
    // Implement redirect to your new login page
    console.log("Redirect to login");
  };

  return (
    <AuthContext.Provider
      value={{
        user,
        isAuthenticated,
        isLoadingAuth: false,
        isLoadingPublicSettings: false,
        authError: null,
        logout,
        navigateToLogin,
      }}
    >
      {children}
    </AuthContext.Provider>
  );
};

export const useAuth = () => useContext(AuthContext);
```

### Step 4: Fix Application Logic

Update `src/App.jsx` to remove any remaining Base44 specific logic.

1.  **Remove Imports**: Remove `NavigationTracker` and `UserNotRegisteredError` imports if they are deleted/unused.
2.  **Simplify `AuthenticatedApp`**: Remove the check for `isLoadingPublicSettings` as that was specific to Base44 app config.

### Step 5: Routing and Pages

The current project seems to rely on an auto-generated `pages.config.js` which is currently empty.

1.  **Create Pages**: Create your page components in `src/pages/` (you may need to create this directory).
2.  **Register Pages**: Manually register them in `pages.config.js` or switch to standard `react-router-dom` route definitions in `App.jsx`.

**Example `pages.config.js` fix:**

```javascript
import Dashboard from "./pages/Dashboard"; // Create this file

export const pagesConfig = {
  mainPage: "Dashboard",
  Pages: {
    Dashboard: Dashboard,
  },
};
```

### Step 6: Backend

The original app used Base44's backend (`/api/apps/public`). This endpoint will no longer work.

- If your app needs data, implementing a standard fetch pattern using `tanstack-query` (already installed) and a backend of your choice (Node.js, Supabase, etc.) is recommended.

## 3. Order of Operations for Efficiency

1.  **Uninstall** the base44 packages immediately to identify all breakages (red squiggles in IDE).
2.  **Fix `vite.config.js`** to ensure the dev server can start.
3.  **Replace `AuthContext`** with the mock version to restore app rendering.
4.  **Fix `App.jsx`** to remove broken component references.
5.  **Build out pages** since the current export appears to lack page content.
