# Library Reservation System

A web app for reserving library books and tables, with admin approval of requests. Built with Lovable.

## Features

- Sign-up and login
- Book and table reservations
- Collection of student details with reservation requests
- Admin page to approve or reject requests
- Live updates to the pending requests list

## How It Works

1. A user signs in and requests a book or a table.
2. The request is saved as pending.
3. An admin approves or rejects it.
4. On approval, the book or table is marked as taken.

## Tech Stack

| Layer | Tools |
|---|---|
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS, shadcn/ui |
| Backend | Supabase (authentication, PostgreSQL, row-level security) |

## Getting Started

### Prerequisites

Node.js and a Supabase project with the SQL files in `supabase/migrations` applied in order.

### Setup

Create a `.env` file in the project folder:

```
VITE_SUPABASE_PROJECT_ID=your_project_id
VITE_SUPABASE_PUBLISHABLE_KEY=your_publishable_key
VITE_SUPABASE_URL=your_project_url
```

Then run:

```bash
npm install
npm run dev
```

Open the link Vite prints.

## Author

Rudrakash Agarwal – [GitHub](https://github.com/rudrakash)

Yes, you can!

To connect a domain, navigate to Project > Settings > Domains and click Connect Domain.

Read more here: [Setting up a custom domain](https://docs.lovable.dev/features/custom-domain#custom-domain)
