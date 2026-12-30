# Team Alum Platform & Admin Portal

Public portal and role-based administrative suite for Team Alum, built with zero-bundler vanilla ES6, Supabase PostgreSQL Row Level Security (RLS), and Vercel.

**Live Demo:** [https://team-alum.vercel.app](https://team-alum.vercel.app)

> **Note:** `sudarshandev-llm/team-alum` is the canonical portal repository (`sudarshandev-llm/Teamalum` is an earlier copy).

> **Screenshot:** _Add a screenshot of the portal here._

---

## Features

- **Public Portal (`index.html`, `script.js`, `style.css`)**: Project directory, team overview, services, and community Q&A ("Ask Us") submission backed by Supabase.
- **Role-Based Admin Portal (`admin.html`, `admin/*.js`)**: Allowlist-gated Google OAuth sign-in with `owner > editor > viewer` hierarchy for triaging inquiries, team roles, settings, and analytics.
- **Allowlist Security (`schema.sql`)**: `public.admin_allowlist` exposes zero client `SELECT`/`INSERT`/`UPDATE` policies and gates profile creation through a `SECURITY DEFINER` predicate `public.is_allowlisted(email)`.
- **SEO & Discovery Files**: Includes `robots.txt`, `sitemap.xml`, `llms.txt`, and `llms-full.txt`.
- **Deployment Note**: Production on Vercel currently deploys two serverless endpoints (`/api/bookstore-codes`, `/api/connected-apps`) described in [`ARCHITECTURE.md`](ARCHITECTURE.md); ensure those files are pushed here if keeping source and production in sync.

## Tech Stack

- **Frontend:** Vanilla HTML5, CSS3, ES6 Modules (zero bundler; `@supabase/supabase-js` loaded via CDN)
- **Backend / Database:** Supabase Auth + PostgreSQL with Row Level Security (RLS)
- **Hosting:** Vercel (`vercel.json`)

## System Architecture

```mermaid
flowchart TB
    Browser[Browser SPA: index.html + admin.html] -->|PostgREST + Auth| SB[(Supabase PostgreSQL + RLS)]
    SB --> ALLOW[admin_allowlist + is_allowlisted SECURITY DEFINER]
    SB --> RBAC[profiles: owner / editor / viewer]
    SB --> QNA[questions + page_views + content_views]
```

*(See [`ARCHITECTURE.md`](ARCHITECTURE.md) and [`SETUP.md`](SETUP.md) for deployment and schema details.)*

## Getting Started

1. Review [`SETUP.md`](SETUP.md) and apply `schema.sql` in your Supabase SQL Editor.
2. Update `supabase-config.js` with your own Supabase project URL and public `anon` key (never commit a `service_role` key).
3. Serve the root folder over HTTP:
   ```bash
   npx serve .
   ```

## What I Learned

_To be added by Sudarshan Hadmode._

## Credits

Built by **Sudarshan Sunil Hadmode** and **Soham Arvind Takale**, with infrastructure operations by **Kaustubh Vishnudas Mudpe**. *(Existing repo mention preserved unchanged pending Phase 3 review.)*

## License

License choice pending confirmation (see Phase 3 review).
