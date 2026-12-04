# Testing and local setupnstration

## Check from CMD (backend running)

```bat
curl http://localhost:5000/api/health
curl "http://localhost:5000/api/destinations?search=goa"
curl -X POST http://localhost:5000/api/auth/login -H "Content-Type: application/json" -d "{\"email\":\"traveller@yatradesk.local\",\"password\":\"Traveller@123\"}"
```

Copy the `token` from the last reply, then:

```bat
set TOKEN=paste_token_here
curl http://localhost:5000/api/bookings -H "Authorization: Bearer %TOKEN%"
curl -i http://localhost:5000/api/users -H "Authorization: Bearer %TOKEN%"
curl -i http://localhost:5000/api/trips
```

Expected: bookings are listed, `/users` returns **403**, and `/trips` without a token returns **401**.

Check that the frontend builds:

```bat
cd frontend
npm run build
```

## Postman

Import `docs/postman_collection.json`. Run a Login request first; it saves the token for the others.

## Walkthrough (about 5 minutes)

1. Provider: log in, add a package (set available dates around today).
2. Log out. Register a new traveller.
3. Search destinations, save one, open a package.
4. Plan a trip, add activities on two days, reorder them.
5. Request a booking, link it to the trip, try a failed payment, then pay.
6. Provider: open Booking requests and confirm.
7. Traveller: see the confirmed status. Refresh to show it persisted.
8. Review: log in as `traveller@yatradesk.local`, open completed booking `TRV-LOCAL0002`, add a review.
   (`TRV-LOCAL0001` is already reviewed. A new booking can be completed only after its travel dates.)
9. Admin: show reports, users, deactivate and reactivate an account.

## Error cases to show

| Try | Result |
| --- | --- |
| Register an existing email | "An account with this email already exists" |
| Book the same package and date twice | duplicate booking message |
| Book more people than seats | seats left message |
| Open `/dashboard/users` as traveller | access refused |
| Open a wrong address | Page not found |
