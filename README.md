# Team Alum Platform & Admin Portal

A zero-bundler ES6 single-page portal and role-based administrative suite backed by Supabase PostgreSQL Row Level Security (RLS) and Vercel Serverless Functions. It separates public project/inquiry submission from allowlist-gated administrative workflows and server-isolated credential calls for connected Team Alum apps.

---

## System Architecture

```mermaid
flowchart TB
    Browser[Browser SPA: index.html + script.js / admin.html] -->|PostgREST + Auth| SB[(Supabase PostgreSQL + RLS)]
    Browser -->|Bearer Token| API1[Vercel Function: /api/bookstore-codes]
    Browser -->|Bearer Token| API2[Vercel Function: /api/connected-apps]

    SB --> ALLOW[admin_allowlist + is_allowlisted SECURITY DEFINER]
    SB --> RBAC[profiles: owner / editor / viewer]
    SB --> QNA[questions + page_views + content_views]

    API1 -->|Verify role=owner + BOOKSTORE_SERVICE_ROLE_KEY| BK[(Bookstore Supabase)]
    API2 -->|Verify role=owner + ATLERA_ANALYTICS_KEY| AT[(Atlera Supabase RPC)]
```

---

## Security & RBAC Mechanics

1. **Allowlist-Gated Profile Provisioning (`schema.sql`)**:
   - `public.admin_allowlist` carries zero client `SELECT`/`INSERT`/`UPDATE` policies, preventing email enumeration from the browser.
   - A `SECURITY DEFINER` predicate `public.is_allowlisted(email)` authorizes profile creation (`WITH CHECK (auth.uid() = id AND public.is_allowlisted(email))`) on first Google OAuth sign-in.
2. **Role Hierarchy (`admin/admin.js`)**:
   - Roles are ordered deterministically: `owner (3) > editor (2) > viewer (1)`.
   - `editor` and `owner` can triage and answer community questions; `owner` exclusively holds user-role promotion and serverless connected-app/bookstore endpoints.
3. **Server-Side Secret Isolation (`api/bookstore-codes.js`, `api/connected-apps.js`)**:
   - Browser requests forward the caller's Supabase bearer token to Vercel serverless handlers, which verify `profiles.role === 'owner'` against Supabase Auth before attaching `BOOKSTORE_SERVICE_ROLE_KEY` or `ATLERA_ANALYTICS_KEY` to downstream project calls.
   - `api/connected-apps.js` explicitly prohibits fabricated or cross-app fallback stats: if an authoritative store cannot be read, it returns `{ status: "unavailable", stats: null }`.

---

## Benchmarks

| Metric | Value | Notes |
| :--- | :--- | :--- |
| Public Client Runtime Dependencies | `0` bundled (ESM `@supabase/supabase-js` via CDN) | Zero build step |
| `api/bookstore-codes` Bundle Size | `~3.35 KB` (Vercel `iad1`) | Observed via `vercel inspect` |
| `api/connected-apps` Bundle Size | `~3.17 KB` (Vercel `iad1`) | Observed via `vercel inspect` |
| Public Landing FCP / LCP | `1,944 ms` FCP / `1,944 ms` LCP (`TTFB: 684 ms`, `CLS: 0.0138`) | Measured in headless Chromium on `team-alum.vercel.app` (`4.7 KB` HTML + `13.6 KB` CSS/JS) |
| Admin Question Triage Query p95 | `[TODO: ADD VERIFIED METRIC]` | Requires authenticated Google OAuth admin session |

---

## Known Limitations & Failure Modes

1. **Client-Only Contact Form (`script.js:250`)**: While the `Ask Us` form (`#ask-form`) persists entries to `public.questions` in Supabase with a 15s race timeout, `#contact-form` displays a client-side confirmation without transmitting to an SMTP or database backend.
2. **Alumni AI Cross-App Token Boundary (`api/connected-apps.js`)**: Connected-app telemetry for Alumni AI is not proxied through Team Alum's server; the admin browser must supply an active Alumni AI founder session token directly to `alumni-ai-teamalum.vercel.app/api/analytics/overview`.
3. **Hardcoded Team Supabase Public Reference**: `TEAM_URL` and the public anon key are embedded in client/serverless source (`supabase-config.js`, `api/*.js`), relying strictly on PostgreSQL RLS policies for authorization enforcement.
4. **CDN ESM Import Dependency**: `supabase-config.js` loads `@supabase/supabase-js@2` from `cdn.jsdelivr.net`, so offline environments without Service Worker cache fail to initialize database mutations.

---

## Local Setup (Under 3 Commands)

```bash
git clone https://github.com/sudarshandev-llm/team-alum.git && cd team-alum
# Apply schema.sql in Supabase SQL editor and update supabase-config.js if targeting a new project
python -m http.server 3000
```

Open `http://localhost:3000` (or `http://localhost:3000/admin.html` for the admin dashboard). Serverless `api/` routes require `vercel dev` with `BOOKSTORE_SERVICE_ROLE_KEY` and `ATLERA_ANALYTICS_KEY` configured.

---

## Credits

Built by **Sudarshan Sunil Hadmode** and **Soham Arvind Takale**, with infrastructure operations by **Kaustubh Vishnudas Mudpe**. See [ARCHITECTURE.md](ARCHITECTURE.md) for internal design trade-offs.
