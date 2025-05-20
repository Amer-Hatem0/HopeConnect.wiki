## 🧱 Architecture Overview

### 🧩 Architecture Style:

* **RESTful API** principles applied to ensure each route corresponds to a resource (GET/POST/PUT/DELETE).
* **Role-based Routing Layer** enables secure, modular access to different sections of the system.
* **A modular routing structure** is used, with each feature (such as orphans, donors, tasks) encapsulated in its own route and controller file.

### 📁 Folder Structure (Backend):

```
HopeConnect/
│
├── controllers/        # All logic for requests (26 controllers)
├── routes/             # Route definitions (26 files)
├── middleware/         # Auth & role-check middlewares
├── config/             # DB connection and environment configs
├── models/             # Optional schema models
├── services/           # Email service, Stripe integration
├── uploads/            # Orphan reports/images
└── server.js           # Main app entry point
```

### 📁 Folder Structure (Frontend):

```
hopeconnect-frontend/
│
├── src/
│   ├── components/           # Reusable components (e.g., Navbar, Cards)
│   ├── pages/                # Route-based pages (Orphans, Campaigns, etc.)
│   ├── assets/               # Images, logos, and static assets
│   ├── App.jsx               # Main app component
│   ├── main.jsx              # Entry point to render the app
│   └── index.css             # Global styles
│
├── public/                  # Static files (e.g., favicon, index.html)
├── .env                     # Environment variables
├── package.json             # Frontend dependencies
└── vite.config.js           # Vite configuration

```
### 🛡️ Middleware & Auth Handling:

* **authMiddleware**: Verifies JWT tokens and authenticates users.
* **roleMiddleware / multiRoleMiddleware**: Restricts route access based on user role.
* Errors and unauthorized access are handled globally and return appropriate status codes and messages.

### 📌 Justification for Design Choices:

* **RESTful structure** makes the system predictable and easy to test/debug via Postman or Swagger.
* **MVC architecture** allows for future scalability and code maintainability.
* **Role-based access** ensures data protection between user types (e.g., donors can’t access admin routes).
* **Multer + uploads directory** allows report and image handling without external services.
* **Decoupled frontend & backend** enhances modularity, enabling independent updates.

 
