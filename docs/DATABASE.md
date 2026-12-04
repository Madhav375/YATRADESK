# Data and storage

## Where data lives

All records are stored in MongoDB, in a database named `travel_booking`. Data stays after a page
refresh or a server restart. The browser keeps only the login token (`localStorage`), never records.

## Flow of one request

React form -> `services/api.js` -> Express route -> auth and role middleware -> controller ->
Mongoose model (validation) -> MongoDB -> JSON response -> React updates the screen.

## Collections

| Collection | Main fields | Links to |
| --- | --- | --- |
| users | name, email (unique), passwordHash, role, phone, city, preferences, companyName, savedTravellers[], savedDestinations[], isActive | destinations |
| destinations | name (unique), location, category, bestSeason, description, images[] | users (createdBy) |
| packages | title, type, description, inclusions[], price, durationDays, capacity, availableFrom, availableTo, images[], status | users (providerId), destinations |
| trips | title, startDate, endDate, travellers, notes | users, destinations |
| itineraryitems | dayNumber, order, time, title, location, notes | trips |
| bookings | bookingRef (unique), packageTitle, unitPrice, startDate, endDate, travellers[], total, status, paymentStatus, paymentRef | users, packages, trips |
| reviews | rating (1-5), comment | users, packages, bookings (one review per booking) |

## Relationship diagram

```mermaid
erDiagram
  USER ||--o{ PACKAGE : provides
  USER ||--o{ TRIP : plans
  USER ||--o{ BOOKING : makes
  USER ||--o{ REVIEW : writes
  DESTINATION ||--o{ PACKAGE : has
  DESTINATION ||--o{ TRIP : "is visited in"
  TRIP ||--o{ ITINERARYITEM : contains
  TRIP |o--o{ BOOKING : groups
  PACKAGE ||--o{ BOOKING : "booked as"
  BOOKING ||--o| REVIEW : receives
```

## Rules enforced by the server

- Passwords are stored only as bcrypt hashes.
- Total price is calculated on the server.
- Seats left = capacity minus travellers in pending and confirmed bookings on that date.
- Booking status: pending -> confirmed -> completed. Pending can be rejected; pending or confirmed
  can be cancelled. Confirmation needs a successful test payment.
- Cancelling or rejecting a paid booking marks it refunded.
- Reviews are allowed only for completed bookings.
- Packages with bookings, and destinations with packages or trips, cannot be deleted.

## Look at the data

With `mongosh` installed (CMD):

```bat
mongosh travel_booking
```

```js
show collections
db.users.find({}, { name: 1, email: 1, role: 1, passwordHash: 1 })
db.bookings.find().sort({ createdAt: -1 }).limit(3)
```

Or open MongoDB Compass, connect to `mongodb://127.0.0.1:27017` and open `travel_booking`.
