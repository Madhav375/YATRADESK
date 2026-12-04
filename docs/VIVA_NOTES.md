# Notes for explaining the code

## Authentication (`controllers/authController.js`, `middleware/auth.js`)

1. Register: the password is checked, hashed with bcrypt and saved. The plain password is not stored.
2. Login: bcrypt compares the password with the hash. If it matches, the server signs a JWT
   containing the user id and `tokenVersion`.
3. The frontend sends the token in the `Authorization` header.
4. `protect` verifies the token and loads the user. `authorize('admin')` checks the role.
5. Changing or resetting a password raises `tokenVersion`, so old tokens stop working.
6. Logout removes the token from the browser.

## Authorization

Roles are checked in the routes. Ownership is checked in controllers, for example
`Trip.findOne({ _id, userId: req.user._id })` and `scopeFor(user)` for bookings.

## Three API routes to explain

**POST /api/bookings** (`bookingController.create`): checks the package is published, the date is in
range, the phone is valid, there is no duplicate and enough seats remain; calculates the total on
the server; saves a booking with a unique reference.

**PATCH /api/bookings/:id/status**: loads the booking only if it belongs to this provider (or the
user is admin), allows only valid status changes (`NEXT_STATUS`), requires payment before
confirming and refunds on rejection.

**PATCH /api/trips/:id/items/:itemId/move**: finds activities on the same day, swaps the `order`
value with the neighbour and returns the sorted itinerary.

## Frontend

- `App.jsx` defines the routes; `ProtectedRoute` guards pages.
- `AuthContext` holds the logged-in user; `ToastContext` shows notifications.
- `useFetch` handles loading and errors; `useAction` handles saving; `useForm` handles inputs.
