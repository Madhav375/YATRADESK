# Yatra Desk: Travel Planning and Booking Platform

Capstone Project 7, Full-Stack Web Development. Travellers explore destinations, plan day-wise
itineraries and book packages. Travel partners manage packages and decide on requests. Admins
manage the whole platform. Payment is simulated for project testing.

## Features

| Role | What they can do |
| --- | --- |
| Visitor | Browse, search and filter destinations and packages, read reviews |
| Traveller | Profile and saved travellers, trips and itinerary (add, edit, reorder, delete), booking, test payment, cancel, review completed trips, save destinations |
| Provider | Manage own packages and destinations, confirm / reject / complete / cancel bookings for own packages |
| Admin | Reports, manage users (role, deactivate), destinations, packages, bookings and reviews |

## Tech stack

- Frontend: React 18, React Router, Vite, Tailwind CSS
- Backend: Node.js, Express (REST API)
- Database: MongoDB with Mongoose
- Authentication: JWT and bcrypt password hashing (`bcryptjs`)

## Folder structure

```
travel-booking-platform/
  backend/
    config/         environment and database connection
    controllers/    business logic
    middleware/     authentication, roles, error handling
    models/         Mongoose schemas
    routes/         API routes
    seed/           initial records
    utils/          shared helpers
    app.js          Express app
    server.js       entry point
  frontend/
    public/         static frontend assets
    src/
      assets/       stylesheet
      components/   reusable UI
      context/      login state and notifications
      hooks/        data loading and forms
      pages/        public, auth, shared, traveller, provider, admin
      services/     API client
      utils/        formatting
  docs/             database, API, testing and viva notes
```

## Requirements

1. Node.js 20 or later: check with `node -v`
2. MongoDB, either of:
   - MongoDB Community Server installed locally (on Windows, install it "as a service"), or
   - a free MongoDB Atlas cluster

## How to run (Windows CMD)

Open the extracted `travel-booking-platform` folder, type `cmd` in the address bar and press Enter.

**Terminal 1: backend**

```bat
cd backend
npm install
npm run seed
npm run dev
```

You should see `MongoDB connected` and `API running on http://localhost:5000/api`.

**Terminal 2: frontend** (open a second CMD window in the project folder)

```bat
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

On Mac or Linux the commands are the same.

> `npm run seed` **erases the database** and loads the initial records again. Run it once at the start,
> or whenever you want a clean local setup.

## Environment variables

Environment files are not included because they contain machine-specific settings and secrets. Create them from the safe examples. Run
`copy .env.example .env` inside that folder.

| File | Name | Purpose |
| --- | --- | --- |
| backend/.env | `PORT` | API port |
| | `NODE_ENV` | `development` or `production` |
| | `MONGO_URI` | database connection string |
| | `JWT_SECRET` | key used to sign login tokens |
| | `JWT_EXPIRES_IN` | login lifetime |
| | `CLIENT_URL` | frontend address allowed by CORS |
| | `SHOW_RESET_LINK` | shows the password reset link on screen (local setup only) |
| frontend/.env | `VITE_API_URL` | backend API address |

Restart the server after changing a `.env` file.

For Atlas, set
`MONGO_URI=mongodb+srv://USER:PASSWORD@YOURCLUSTER.mongodb.net/travel_booking`
and add your IP address under Network Access in Atlas.

## Local accounts

| Role | Email | Password |
| --- | --- | --- |
| Admin | admin@yatradesk.local | Admin@123 |
| Provider | provider@yatradesk.local | Provider@123 |
| Traveller | traveller@yatradesk.local | Traveller@123 |

## Common problems

| Message | Fix |
| --- | --- |
| `Could not connect to MongoDB` | Start MongoDB (Windows: Services, "MongoDB Server") or check `MONGO_URI` |
| `Missing environment variables` | Create `backend/.env` from `.env.example` |
| `Cannot reach the server` in the browser | Keep the backend terminal running |
| `EADDRINUSE` or port in use | Close the other program using port 5000 or 5173 |
| PowerShell blocks `npm` | Use CMD instead |

## Push to GitHub

Create an empty repository on GitHub, then from the project folder:

```bat
git init
git add .gitignore README.md docs
git commit -m "Add project documentation"
git add backend
git commit -m "Add Express API, models and seed data"
git add frontend .prettierrc
git commit -m "Add React frontend"
git branch -M main
git remote add origin YOUR_REPOSITORY_URL
git push -u origin main
```

Run `git status` before pushing and confirm that no `.env` file is listed. Keep committing as you
make your own changes.

## Deployment (optional)

1. Database: MongoDB Atlas.
2. Backend on Render or Railway: root folder `backend`, build `npm install`, start `npm start`.
   Set the variables above, with `NODE_ENV=production`, `SHOW_RESET_LINK=false` and `CLIENT_URL`
   set to the frontend address. For initial records, run `npm run seed` from your computer with
   `MONGO_URI` pointing to Atlas (before changing `NODE_ENV`).
3. Frontend on Vercel or Netlify: root folder `frontend`, build `npm run build`, output `dist`,
   variable `VITE_API_URL=https://YOUR-BACKEND/api`.

Change the initial passwords on any public deployment.

## Limitations

- No email service: password reset uses an on-screen reset link.
- Payment is simulated. No card details are collected.
- Images are added as links or file paths; there is no file upload.
- Seat checks are not locked against two requests arriving at the same instant.

## Credits

Built with the libraries listed above. Fonts: Bricolage Grotesque and Source Sans 3 (Google Fonts).
Destination cards use regular travel photographs loaded from Unsplash. Initial people and companies are fictional. Initial code was generated with AI assistance (Claude); follow your course's policy on
declaring this.
