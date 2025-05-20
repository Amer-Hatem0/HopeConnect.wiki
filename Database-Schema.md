## 📊 Database Schema  

### **List of Key Tables:**

1. `users`
2. `donors`
3. `volunteers`
4. `orphans`
5. `donations`
6. `donation_categories`
7. `sponsorships`
8. `emergency_donations`
9. `book_donations`
10. `pickup_requests`
11. `logistics_tracking`
12. `partners`
13. `campaigns`
14. `volunteer_campaigns`
15. `orphan_volunteers`
16. `service_requests`
17. `orphan_reports`
18. `orphan_updates`
19. `reviews`
20. `ratings`
21. `tasks`
22. `organizations`

---

### **Description of Relationships:**

* `users` → One-to-One → `donors`, `volunteers`, `orphans` (via `user_id`)
* `donors` → One-to-Many → `donations`, `book_donations`, `sponsorships`, `emergency_donations`, `ratings`, `reviews`
* `orphans` → One-to-Many → `sponsorships`, `orphan_reports`, `orphan_updates`, `service_requests`, `ratings`, `reviews`
* `volunteers` → One-to-Many → `service_requests`, `volunteer_campaigns`, `tasks`
* `campaigns` → Many-to-Many → `volunteers` (via `volunteer_campaigns`)
* `donations` → One-to-One → `logistics_tracking`, `pickup_requests`
* `service_requests` → One-to-One → `donations` (linked later)
* `ratings` → Optional foreign keys to multiple entities: `orphans`, `campaigns`, `services`
* `partners` and `organizations` provide metadata and support affiliation/verification

---
