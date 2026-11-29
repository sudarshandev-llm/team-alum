# Architecture — Team Alum Platform & Admin Portal

## 1. Design Rationale & Technology Choices

| Layer | Choice | Alternative | Trade-off |
| :--- | :--- | :--- | :--- |
| **Public & Admin Frontend** | Vanilla HTML5 / CSS3 / Native ES6 Modules | Next.js / React SPA | Zero build pipeline and minimal asset transfer; requires manual DOM escaping (`escapeHtml` / `escapeAttr`) instead of JSX auto-escaping. |
| **Database & Auth** | Supabase PostgreSQL + Google OAuth + RLS | Custom Express + JWT backend | Eliminates always-on server costs and delegates row isolation to PostgreSQL policies (`security_invoker` views), requiring careful SQL migrations (`schema.sql`, `schema-safe.sql`, `admin-fixes.sql`). |
| **Privileged Cross-Project Actions** | Vercel Node.js Serverless (`api/*.js`) | Direct browser calls with stored secrets | Keeps `BOOKSTORE_SERVICE_ROLE_KEY` and `ATLERA_ANALYTICS_KEY` off the client while verifying caller ownership via `/auth/v1/user` + `profiles.role`. |
| **Cache Strategy (`vercel.json`)** | `no-cache, no-store` on `script.js` & `supabase-config.js` | Immutable hashed bundles | Necessary because unhashed ES module filenames would otherwise serve stale client logic across deployments. |

---

## 2. Client State & Navigation Model (`script.js`)

- Six horizontal slide transitions (`PAGES = ['home', 'about', 'services', 'projects', 'ask', 'contact']`) managed via a transition lock (`isTransitioning`) to prevent overlapping CSS keyframe states during rapid pill/arrow-key clicks.
- Fire-and-forget telemetry (`trackPageView`, `trackContentView`) dynamically imports `supabase-config.js` inside `try/catch` so database or network interruptions never block page navigation.

---

## 3. Admin Portal Modularity (`admin/`)

- `admin.js`: Auth gate, allowlist verification, role precedence, and lazy dynamic `import()` per section (`overview`, `questions`, `content`, `analytics`, `team`, `bookstore`, `connected`, `settings`).
- `admin-questions.js` / `admin-analytics.js` / `admin-team.js`: Isolated module controllers querying Supabase views hardened with `security_invoker`.
- `admin-bookstore.js` & `admin-connected.js`: Authenticated `fetch` wrappers against `/api/bookstore-codes` and `/api/connected-apps`.
