# Maa Mahamaya Cup — Tournament Registration

A mobile-first registration and organizer review app for a community tournament. Players submit their details, profile photo, and payment receipt; organizers review submissions, manage decisions, and export registration data.

**Live app:** [maa-mahamaya-cup.vercel.app](https://maa-mahamaya-cup.vercel.app)

This project takes a real workflow from a public form through validation, file handling, data storage, and an organizer dashboard.

## What it does

- Guides players through a three-step registration flow.
- Validates required fields, Indian mobile numbers, consent, file size, and duplicate registrations.
- Compresses and crops optional profile photos in the browser before upload.
- Keeps Supabase secret credentials on the server and routes submissions through Next.js handlers.
- Gives organizers an authenticated dashboard to review registrations, approve or reject them, and export a CSV.
- Stores payment receipts in a private bucket and serves admin previews with short-lived signed URLs.

## Architecture

~~~mermaid
flowchart LR
    Player[Player] --> Form[Registration form]
    Form --> Route[Next.js registration route]
    Route --> Validation[Validation and duplicate checks]
    Validation --> DB[(Supabase Postgres)]
    Form --> Upload[Server-side file upload]
    Upload --> Storage[(Supabase Storage)]
    Organizer[Organizer] --> Admin[Admin dashboard]
    Admin --> AdminAPI[Protected admin routes]
    AdminAPI --> DB
    AdminAPI --> Storage
~~~

## Stack

- Next.js App Router and React
- TypeScript and Tailwind CSS
- React Hook Form and Zod
- Supabase Postgres and Storage
- Framer Motion and react-easy-crop

## Run locally

Requirements: Node.js 18.17+ and npm.

~~~bash
npm install
cp .env.example .env.local
npm run dev
~~~

Open [http://localhost:3000](http://localhost:3000).

Create a Supabase project, then run [supabase/schema.sql](./supabase/schema.sql) in its SQL Editor. Add these values to .env.local:

~~~env
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SECRET_KEY=your-server-only-secret-key
ADMIN_USER_ID=choose-a-private-admin-id
ADMIN_PASSWORD=use-a-long-unique-password
~~~

The Supabase secret and admin credentials must stay server-side. Do not add .env.local to Git.

## Smoke-check the flow

1. Open /register at a phone-sized viewport and complete the form with sample data.
2. Confirm a registration code is returned.
3. Open /admin, sign in with the configured admin values, and review the new registration.
4. Check the CSV export and verify receipt previews load only in the admin flow.

Available project checks:

~~~bash
npm run lint
npm run build
~~~

## Security notes

- Public submissions go through a server route; the Supabase secret key is not sent to the browser.
- Registration rows use row-level security with no public read policy.
- Receipt storage is private; admin previews use short-lived signed URLs.
- Admin access currently uses environment credentials and an HttpOnly signed cookie. For a larger production rollout, replace this with a managed identity provider and add rate limiting at the edge.

## Project map

~~~text
app/                 Pages and server route handlers
components/          Registration flow and admin UI
lib/                 Validation, storage, auth, and tournament settings
supabase/schema.sql  Database and storage policies
public/              Tournament branding assets
~~~


## Delivery notes

### Workflow and design choices

The registration flow collects player details and supporting images, then gives organizers a single place to review submissions and export a CSV. The public form is designed for phones, where players can crop a profile photo before submitting it.

- **Form validation:** React Hook Form manages the steps and Zod defines the input rules. The server also validates submissions before recording them.
- **Image handling:** Browser compression reduces the size of uploads. The tradeoff is extra processing on the player’s device.
- **Data layer:** Supabase provides Postgres and file storage, keeping the deployment small for a community tournament. Local use requires a configured Supabase project and the included schema.
- **Operations:** The organizer dashboard supports review decisions and CSV export. A larger rollout would benefit from automated checks and monitoring of failed submissions.

### Explore the implementation

- [Registration wizard](./components/RegistrationWizard.tsx)
- [Registration route](./app/api/register/route.ts)
- [Organizer dashboard](./components/AdminDashboard.tsx)
- [Database schema](./supabase/schema.sql)
