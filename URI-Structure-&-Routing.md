 ## 🌐 URI Structure & Routing

### 🔗 Base URL:
```
http://localhost:5000/api
```

### 📁 Route Organization:
The system includes approximately **100 RESTful API endpoints**, meticulously organized by feature modules such as `orphans`, `donors`, `volunteers`, `campaigns`, and more.

Each route follows REST principles and is grouped logically to reflect the corresponding backend controller and business logic. Middleware functions are applied consistently for:
- 🔐 **Authentication** using JWT tokens
- 🎯 **Role-based authorization** (e.g., admin-only routes)
- ✅ **Validation and error handling** where applicable

### 🔹 Admin Test Routes:
- `POST /api/admin-only` – Test route for admin role access


### 🔹 Auth Routes:
- `POST /api/auth/register` – Register a new user
- `POST /api/auth/login` – Login and receive JWT token


### 🔹 Book Donations Routes:
- `GET /api/book-donations/by-orphan/:id` – Get book donations for an orphan
- `GET /api/book-donations/by-donor/:donorId` – Get book donations by donor
- `POST /api/book-donations` – Donate a book


### 🔹 Campaigns Routes:
- `GET /api/campaigns` – Get all campaigns
- `POST /api/campaigns` – Create new campaign
- `PUT /api/campaigns/:id` – Update a campaign
- `DELETE /api/campaigns/:id` – Delete a campaign
- `GET /api/campaigns/volunteer/:volunteerId` – Get campaigns by volunteer
- `POST /api/campaigns/join` – Volunteer joins campaign
- `POST /api/campaigns/leave` – Volunteer leaves campaign


### 🔹 Categories Routes:
- `GET /api/categories` – Get all donation categories


### 🔹 Dashboard Routes:
- `GET /api/dashboard/stats` – Get dashboard statistics


### 🔹 Donations Routes:
- `GET /api/donations` – Get all donations
- `POST /api/donations` – Create a new donation
- `GET /api/donations/with-pickup/:donorId` – Get donations with pickup
- `GET /api/donations/by-donor/:donorId` – Get donations by donor


### 🔹 Donors Routes:
- `GET /api/donors` – Get all donors
- `GET /api/donors/:id` – Get donor by ID
- `POST /api/donors` – Create donor profile
- `PATCH /api/donors/:id` – Update donor profile
- `DELETE /api/donors/:id` – Delete donor
- `PUT /api/donors/:id/verify` – Verify donor (admin only)


### 🔹 Email Routes:
- `POST /api/emails/impact-summary` – Send impact summary emails to all donors


### 🔹 Emergency Donations Routes:
- `POST /api/emergency-donations` – Create emergency donation
- `GET /api/emergency-donations` – Get all emergency donations
- `GET /api/emergency-donations/by-donor/:donorId` – Get donor's emergency donations


### 🔹 External APIs Routes:
- `GET /api/education/books` – Search books from Open Library
- `GET /api/health/covid` – Get COVID-19 stats


### 🔹 Impact Reports Routes:
- `GET /api/impact/top-donors` – Top donors report
- `GET /api/impact/successful-campaigns` – Successful campaigns report
- `GET /api/impact/most-supported-orphans` – Most supported orphans
- `GET /api/impact/top-volunteers` – Top volunteers
- `GET /api/impact/pdf` – Generate PDF report


### 🔹 Logistics Routes:
- `GET /api/logistics/track/:donationId` – Track logistics by donation
- `GET /api/logistics/admin-donations` – Admin pickup view
- `PUT /api/logistics/track/:donationId` – Update tracking status


### 🔹 Orphan Reports Routes:
- `POST /api/orphan-reports/upload` – Upload orphan report (image)
- `GET /api/orphan-reports/:orphanId` – Get reports for orphan


### 🔹 Orphan Updates Routes:
- `GET /api/orphan-updates/:orphanId` – Get orphan updates
- `POST /api/orphan-updates` – Add update (admin only)
- `GET /api/orphan-updates/:orphanId` – Get orphan updates
- `POST /api/orphan-updates` – Create orphan update


### 🔹 Orphans Routes:
- `GET /api/orphans` – Get all orphans
- `GET /api/orphans/:id` – Get orphan by ID
- `POST /api/orphans` – Create new orphan (admin only)
- `PUT /api/orphans/:id` – Update orphan data
- `POST /api/orphans/upload-report` – Upload orphan report file
- `DELETE /api/orphans/:id` – Delete orphan


### 🔹 Partners Routes:
- `POST /api/partners` – Create new partner
- `GET /api/partners` – Get all partners
- `POST /api/partners` – Create a new partner entry
- `GET /api/partners` – Retrieve all partners


### 🔹 Pickup Requests Routes:
- `POST /api/pickup` – Schedule a pickup
- `GET /api/pickup/all` – Get all pickups


### 🔹 Ratings Routes:
- `POST /api/ratings` – Create rating
- `GET /api/ratings` – Get all ratings
- `GET /api/ratings/donor/:donorId` – Get donor ratings


### 🔹 Reports Routes:
- `GET /api/reports/donations/pdf` – Download donation PDF report
- `GET /api/reports/orphans/excel` – Download orphan Excel report
- `GET /api/reports/donations/pdf` – Download donations report PDF
- `GET /api/reports/orphans/excel` – Download orphan report Excel


### 🔹 Reviews Routes:
- `GET /api/reviews` – Get all reviews
- `POST /api/reviews` – Create a review


### 🔹 Service Requests Routes:
- `GET /api/service-requests` – Get all service requests
- `POST /api/service-requests` – Create new request
- `PUT /api/service-requests/:id` – Update request
- `DELETE /api/service-requests/:id` – Delete request


### 🔹 Sponsorships Routes:
- `GET /api/sponsorships` – Get all sponsorships
- `POST /api/sponsorships` – Create a sponsorship
- `GET /api/sponsorships/by-orphan/:orphanId` – Sponsorships by orphan
- `GET /api/sponsorships/by-donor/:donorId` – Sponsorships by donor


### 🔹 Stripe Routes:
- `POST /api/stripe/create-checkout-session` – Start Stripe payment session
- `POST /api/stripe/create-checkout-session` – Initiate Stripe checkout session


### 🔹 Tasks Routes:
- `GET /api/tasks/available` – Get available tasks
- `GET /api/tasks/assigned/:volunteerId` – Tasks assigned to volunteer
- `PUT /api/tasks/assign/:taskId` – Assign task to volunteer
- `PUT /api/tasks/unassign/:taskId` – Unassign volunteer from task
- `PUT /api/tasks/complete/:taskId` – Mark task as complete
- `PUT /api/tasks/:id/complete` – Complete task
- `PUT /api/tasks/assign/:taskId` – Assign volunteer to task
- `PUT /api/tasks/unassign/:taskId` – Unassign volunteer from task
- `PUT /api/tasks/complete/:taskId` – Mark task as complete
- `PUT /api/tasks/:id/complete` – Alternative complete task


### 🔹 Transparency Routes:
- `GET /api/transparency` – Get donor transparency report
- `GET /api/transparency` – View donor transparency report


### 🔹 Volunteers Routes:
- `GET /api/volunteers` – Get all volunteers
- `GET /api/volunteers/:id` – Get volunteer by ID
- `POST /api/volunteers` – Create volunteer profile
- `PUT /api/volunteers/:id` – Update volunteer profile
- `DELETE /api/volunteers/:id` – Delete volunteer
- `DELETE /api/volunteers/:id` – Delete a volunteer



### 🔐 Middleware Notes:
- `authMiddleware`: Validates JWT token
- `roleMiddleware('admin')`: Restricts access to admin only
- `multiRoleMiddleware(['admin', 'donor', 'user'])`: Allows multiple roles to access
- Most POST, PUT, and DELETE routes are protected by role-based middleware
