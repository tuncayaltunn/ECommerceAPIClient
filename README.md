# ETicaret Client

An Angular 14 single-page e-commerce application built as the frontend client for a .NET backend API. This project was developed as part of a bootcamp curriculum and is intended as a **learning / portfolio project**, not a production system.

It covers the full stack of a typical e-commerce frontend: authentication with JWT + refresh tokens, a public storefront, a shopping basket, an order flow, an admin panel with role-based authorization, file uploads with drag-and-drop, and real-time notifications via SignalR.

> **Note:** The backend API for this project is maintained in a separate repository on the same GitHub account. The client expects that backend to be running locally before you start it.

---

## Features

### Storefront (public side)
- **Home page** with product listings
- **Product catalog** with server-side pagination (`/products/:pageNo`)
- **Shopping basket** — add, update quantity, remove items
- **Checkout flow** — create an order from the basket
- **User registration** with reactive forms and validation
- **Login / logout** with JWT-based authentication
- **Password reset** via email link (request → verify token → set new password)

### Admin panel (`/admin`)
- **Dashboard** as the admin landing page
- **Product management** — list, create, update, delete, upload product images (drag-and-drop multi-file upload)
- **Order management** — list orders, view order details, mark orders as complete
- **Customer management**
- **User management**
- **Role management** — create and assign roles
- **Authorization menu** — dynamically assign endpoint-level permissions to roles

### Cross-cutting concerns
- **JWT authentication** via `@auth0/angular-jwt`
- **Refresh token flow** handled by a global HTTP error interceptor on `401 Unauthorized`
- **Route guarding** for admin routes
- **Real-time notifications** via `@microsoft/signalr`
- **Global error handling** via `HttpInterceptor`
- **Spinner / toast / alert** feedback layer using `ngx-spinner`, `ngx-toastr`, and `alertify.js`
- **File upload component** reused by both products and other uploads, built on `ngx-file-drop`

---

## Tech Stack

| Layer | Library |
| --- | --- |
| Framework | Angular 14 |
| Language | TypeScript 4.7 |
| UI kit | Angular Material 13, Bootstrap 5 |
| HTTP / Auth | `@angular/common/http`, `@auth0/angular-jwt` |
| Real-time | `@microsoft/signalr` |
| Forms | Angular Reactive Forms |
| Notifications | `ngx-toastr`, `alertify.js` |
| Loading indicator | `ngx-spinner` |
| File upload | `ngx-file-drop` |
| Styling | SCSS |
| Testing | Karma + Jasmine |

---

## Project Structure

```
src/app/
├── admin/              # Admin panel module (dashboard, products, orders, users, roles…)
├── ui/                 # Public storefront module (home, products, basket, login, register…)
├── services/
│   ├── common/         # HTTP client wrapper, auth, interceptors, SignalR, domain services
│   ├── admin/          # Admin-only UI helpers (alertify service, etc.)
│   └── ui/             # UI-only helpers (toastr service, etc.)
├── guards/             # Route guards (AuthGuard)
├── contracts/          # Request/response DTOs grouped by domain
├── entities/           # Domain entities shared across the app
├── dialogs/            # Reusable Angular Material dialogs
├── directives/         # Custom directives
├── base/               # Base component with shared spinner helpers
└── app.module.ts       # Root module wiring
```

The project separates **storefront (ui)** and **admin** as two independent feature modules, with shared services under `services/common`.

---

## Prerequisites

- **Node.js** 16.x or 18.x (Angular 14 does not support Node 20+)
- **npm** 8+
- **Angular CLI 14** (optional, `npx` works too)
- A running instance of the **backend API** (see the sibling repository on this GitHub account)

---

## Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/ETicaretAPIClient.git
cd ETicaretAPIClient
```

### 2. Install dependencies
```bash
npm install
```

### 3. Start the backend
Make sure the companion backend API is running locally. The client is currently configured to talk to the backend at:

- **REST API:** `https://localhost:7285/api`
- **SignalR hub:** `http://localhost:7285/`

These values are configured in [`src/app/app.module.ts`](src/app/app.module.ts) via Angular injection tokens (`baseUrl`, `baseSignalRUrl`) and in the JWT `allowedDomains` list. If your backend runs on a different port, update these values accordingly.

### 4. Run the development server
```bash
npm start
# or
ng serve
```

Navigate to [http://localhost:4200/](http://localhost:4200/). The app will automatically reload whenever you change a source file.

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Starts the dev server on port 4200 |
| `npm run build` | Production build into `dist/eticaret-client` |
| `npm run watch` | Development build in watch mode |
| `npm test` | Runs unit tests via Karma + Jasmine |

---

## Authentication Flow

1. User submits credentials via **Login**.
2. Backend returns an `accessToken` and a `refreshToken`, both stored in `localStorage`.
3. Every outgoing HTTP request gets the access token attached automatically by `@auth0/angular-jwt`'s `JwtInterceptor` (because `localhost:7285` is in `allowedDomains`).
4. If any response comes back with `401 Unauthorized`, the global `HttpErrorHandlerInterceptorService` attempts a silent `refreshtokenlogin` call using the stored refresh token.
5. Protected routes are gated by `AuthGuard`, and admin sub-routes additionally require successful identity checks.

---

## Screenshots

> _Placeholder — add screenshots of the home page, product list, basket, admin dashboard, and product creation dialog here. Store them under `docs/screenshots/` and link them below._

```
docs/
└── screenshots/
    ├── home.png
    ├── products.png
    ├── basket.png
    └── admin-dashboard.png
```

---

## Learning Outcomes

While building this project I practiced:

- Structuring a medium-sized Angular application with feature modules and lazy loading
- Implementing JWT-based authentication with refresh token rotation on the client side
- Writing a reusable `HttpClientService` wrapper over `HttpClient` to standardize request building
- Using `HttpInterceptor` for cross-cutting concerns (error handling, token refresh)
- Route guarding with `CanActivate`
- Reactive forms with validators
- Integrating Angular Material dialogs, Bootstrap layouts, and third-party UX libraries together
- Real-time client/server communication with SignalR
- Role-based authorization on the client (endpoint menu, role assignment)
- Drag-and-drop multi-file uploads

## Known Limitations & Things I'd Improve

This is a learning project and there are several areas I would tighten up in a production version:

- **Environment configuration** — the backend URL is currently hard-coded in `app.module.ts`. I'd move it to `environment.ts` / `environment.prod.ts`.
- **Auth state management** — the authenticated flag is currently a module-level variable; I'd migrate it to a `BehaviorSubject` so the UI reacts to login/logout without a page refresh.
- **Token storage** — `localStorage` is convenient but vulnerable to XSS. In production I'd prefer `httpOnly` cookies issued by the backend.
- **Refresh token retry** — after a successful token refresh, the original failed request should be replayed automatically inside the interceptor.
- **Checkout UX** — the order creation flow needs a real form for shipping address and order notes instead of placeholder values.
- **Type safety** — stricter `tsconfig` (`strict: true`, `noImplicitAny`) and removing the jQuery global dependency.
- **Tests** — unit tests are scaffolded but not written; I'd add meaningful coverage for services and guards.

---

## Acknowledgments

This project was built during a bootcamp, following an instructor-led curriculum. It is published here as part of my personal portfolio to demonstrate my Angular and full-stack learning journey. The backend companion repository is available on the same GitHub account.
