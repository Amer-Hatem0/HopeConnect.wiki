Welcome to the HopeConnect wiki!
 
 
## 🛠️ Technologies & Tools Used

### 🔧 Backend:

* **Node.js** with **Express.js** was used to build a scalable, non-blocking RESTful API.
* **Multer** for handling file uploads (images, reports).
* **JWT (JSON Web Tokens)** for secure authentication and role-based authorization.
* **dotenv** for environment configuration.
* **MySQL2** as the database driver.

### 🎨 Frontend:

* **React.js** for building a dynamic and component-based UI.
* **Vite** as the frontend bundler for faster build and development time.
* **Tailwind CSS** for utility-first styling and responsive design.
* **Axios** for API communication.
* **React Router DOM** for client-side routing and navigation.

### 🗄️ Database:

* **MySQL** as the primary relational database.
* The schema follows a normalized design with multiple tables:

  * `users`, `donors`, `orphans`, `volunteers`, `donations`, `sponsorships`, `campaigns`, `pickup_requests`, `orphan_reports`, `reviews`, and more.
* Relationships are enforced via foreign keys.

### 🔐 Auth:

* **JWT-based Authentication** with role-based access control.
* Middleware layers to protect routes depending on user roles: `admin`, `donor`, `volunteer`, and `orphan`.

### 🌐 External APIs:

* **Stripe API** for processing and simulating secure payment sessions.
* **Open Library API** for searching and retrieving book data for donations.
* **Disease.sh API** for integrating live health-related statistics (e.g., COVID-19 data).

### 🚀 Deployment (if applicable):

* The system is ready for deployment on **Render**, **Vercel**, or **Heroku**.
* MySQL can be hosted via **PlanetScale** or **ClearDB** (for Heroku).
* The frontend can be deployed using **Vercel** or **Netlify**, with `.env` environment variables managed via secure dashboards.




| Layer           | Tools & Technologies                                  |
|-----------------|-------------------------------------------------------|
| Backend         | Node.js, Express.js, Multer, JWT, MySQL               |
| Frontend        | React.js, Tailwind CSS, React Router DOM              |
| Database        | MySQL (22+ tables with relational integrity)          |
| Authentication  | JWT-based token system with role-based middleware     |
| External APIs   | OpenLibrary API, Disease.sh COVID API                 | 



---