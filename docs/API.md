# API endpoints

Base URL: `http://localhost:5000/api`. Protected routes need the header
`Authorization: Bearer <token>`. Errors are returned as `{ "message": "..." }`.

Status codes: 200 ok, 201 created, 400 invalid input, 401 not logged in, 403 not allowed,
404 not found, 409 duplicate or conflict.

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| GET | /health | public | server check |
| POST | /auth/register | public | create traveller or provider account |
| POST | /auth/login | public | log in, returns token |
| POST | /auth/forgot-password | public | create reset link |
| POST | /auth/reset-password/:token | public | set new password |
| GET | /auth/me | logged in | current user |
| PUT | /auth/profile | logged in | update profile |
| PUT | /auth/change-password | logged in | change password |
| GET | /destinations | public | list (search, category, season, page) |
| GET | /destinations/:id | public | details and packages |
| POST | /destinations | admin, provider | create |
| PUT / DELETE | /destinations/:id | admin, or provider who added it | update / delete |
| GET | /destinations/saved | traveller | saved list |
| POST | /destinations/:id/save | traveller | save or unsave |
| GET | /packages | public | list (search, type, destination, minPrice, maxPrice, sort, page) |
| GET | /packages/manage | admin, provider | own packages (admin: all) |
| GET | /packages/:id | public | details and reviews |
| GET | /packages/:id/availability?date= | public | seats left |
| POST | /packages | admin, provider | create |
| PUT / DELETE | /packages/:id | admin, owner provider | update / delete |
| GET / POST | /trips | traveller | list / create |
| GET / PUT / DELETE | /trips/:id | owner | view / update / delete |
| POST | /trips/:id/items | owner | add activity |
| PUT / DELETE | /trips/:id/items/:itemId | owner | edit / delete activity |
| PATCH | /trips/:id/items/:itemId/move | owner | reorder (`up` or `down`) |
| GET | /bookings | logged in | list, limited by role |
| POST | /bookings | traveller | request booking |
| GET | /bookings/:id | owner, package provider, admin | details |
| POST | /bookings/:id/pay | owner | test payment (`success` or `failure`) |
| PATCH | /bookings/:id/cancel | owner | cancel |
| PATCH | /bookings/:id/status | package provider, admin | confirm, reject, complete, cancel |
| GET | /reviews | traveller, admin | own reviews (admin: all) |
| POST | /reviews | traveller | review a completed booking |
| PUT | /reviews/:id | author | edit |
| DELETE | /reviews/:id | author, admin | delete |
| GET | /users | admin | list users |
| PATCH | /users/:id | admin | change role or status |
| GET | /dashboard | logged in | summary for the role |

A Postman collection is in `docs/postman_collection.json`.
