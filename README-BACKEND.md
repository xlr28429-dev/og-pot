# Backend — what was added

Your site runs on **TanStack Start**, which is a full-stack framework — there's no separate
Express/Node server to stand up. The "backend" is just server-only code living inside this
same project (in `src/lib`, `src/server-functions`, `src/routes/admin`), deployed together
with the frontend on Vercel.

## What it does

1. **Visitor tracking** (`src/server-functions/tracking.ts`) — every page load logs:
   country / region / city (resolved from IP via [ipapi.co](https://ipapi.co), free tier,
   no key needed), page path, referrer, user agent, and a random session id stored in a
   cookie. The raw IP is **never stored** — only a salted one-way hash (`ipHash`), so the
   database can't be used to directly identify someone's exact address.
2. **Click tracking** — the "Message on Instagram" button now logs a click event before
   opening Instagram, so you can see how many visitors actually try to reach you there.
3. **Admin dashboard** at `/admin` (protected) — shows total views, top countries, recent
   clicks, and a paginated visit log. Login at `/admin/login`.
4. **Security**
   - Passwords hashed with bcrypt (12 rounds), never stored in plain text.
   - Admin sessions are signed JWTs in an `httpOnly`, `Secure`, `SameSite=Strict` cookie —
     not readable or forgeable from JavaScript.
   - Login endpoint is rate-limited and auto-locks an account for 15 minutes after 5 failed
     attempts, with a generic error message so it can't be used to guess valid usernames.
   - All server-function inputs are validated with `zod` — nothing untrusted reaches the
     database unchecked.
   - Security response headers (CSP, `X-Frame-Options`, `X-Content-Type-Options`, HSTS,
     `Permissions-Policy`) are set on every response in `src/start.ts`.
   - `.env` is git-ignored — secrets never get committed.

## One thing to know about "collecting names"

There's no way to capture a visitor's real name automatically — browsers don't expose that,
and doing so covertly isn't something I'll build. If you want visitor names, add a contact
form (happy to build one) where people type their own name/email, which is the standard,
legitimate way sites gather that.

## Also worth knowing (privacy/legal)

Logging country/city from IP addresses is normal, low-risk analytics (the same category as
Google Analytics, Plausible, Fathom). But depending on where your visitors are (e.g. the EU),
storing *any* personal data — even hashed IPs — can fall under GDPR-style rules that expect a
short privacy note on the site. Consider adding one sentence in the footer like "This site
logs anonymized visit analytics" with a link to a short privacy blurb. Not legal advice — just
worth 10 minutes if you expect real traffic.

---

## Setup

### 1. Install the new dependencies

```bash
bun install
```

(Adds `mongoose`, `bcryptjs`, `jsonwebtoken`.)

### 2. Create a MongoDB database

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register) → create a free
   (M0) cluster.
2. **Database Access** → add a database user + password.
3. **Network Access** → add `0.0.0.0/0` (allow from anywhere — required since Vercel's
   serverless functions don't have static IPs).
4. **Connect** → "Drivers" → copy the connection string.

### 3. Configure environment variables

```bash
cp .env.example .env
```

Fill in `.env`:

- `MONGODB_URI` — the connection string from step 2.
- `ADMIN_JWT_SECRET` — run `openssl rand -hex 32` and paste the output.
- `IP_HASH_SALT` — run `openssl rand -hex 16` and paste the output.

### 4. Create your admin login

```bash
bun run create-admin yourusername "a-strong-password-here"
```

Run this again any time to reset the password.

### 5. Run it

```bash
bun run dev
```

Visit `/admin/login`, sign in, and you'll land on `/admin`.

### 6. Deploy to Vercel

1. Push this repo to GitHub and import it in Vercel.
2. In **Project Settings → Environment Variables**, add `MONGODB_URI`,
   `ADMIN_JWT_SECRET`, `IP_HASH_SALT`, and set `NODE_ENV=production`.
3. Deploy. Vercel serves everything over HTTPS by default, which is required for the
   `Secure` cookie flags to work.

## Files added/changed

```
src/lib/mongodb.ts              MongoDB connection (serverless-safe singleton)
src/lib/models/Visitor.ts       Page-view schema
src/lib/models/ClickEvent.ts    Outbound-click schema
src/lib/models/AdminUser.ts     Admin account schema
src/lib/auth.ts                 Password hashing + session JWT + cookie helpers
src/lib/geo.ts                  IP → country/city lookup, IP hashing
src/lib/rateLimit.ts            In-memory rate limiter (see caveat in file)
src/server-functions/tracking.ts   trackVisit / trackClick
src/server-functions/admin.ts      adminLogin / adminLogout / getDashboardData
src/routes/admin/login.tsx      Login page
src/routes/admin/index.tsx      Protected dashboard
src/routes/__root.tsx           Calls trackVisit on mount        (edited)
src/components/portfolio/Portfolio.tsx  Logs Instagram clicks    (edited)
src/start.ts                    Adds security headers            (edited)
scripts/create-admin.ts         CLI to create/reset the admin user
.env.example
.gitignore                      Explicitly ignores .env          (edited)
package.json                    New deps + create-admin script   (edited)
```

## Known caveats to be aware of

- **Rate limiting is per-instance.** On Vercel's serverless functions it resets on cold
  starts and doesn't share state across instances. It slows down casual abuse but isn't a
  hard guarantee — for real protection, add Vercel's Firewall/Attack Challenge Mode, or
  swap `src/lib/rateLimit.ts` for `@upstash/ratelimit` (Redis-backed, works correctly
  across serverless instances).
- **ipapi.co free tier** allows ~1,000 lookups/day. Fine for a portfolio site; if you get
  more traffic, switch to a paid geo-IP provider (ipinfo.io, MaxMind) — only `src/lib/geo.ts`
  needs to change.
- **TanStack Start's server-function cookie/header API** (`getWebRequest`, `getCookie`,
  `setCookie`) moves fast between versions. Everything here was written against the API
  documented for `@tanstack/react-start` ^1.168, matching what's in your `package.json` —
  if `bun install` or `bun run dev` shows import errors from `@tanstack/react-start/server`,
  check that package's current docs for the exact export names, since it's evolved this API a
  couple of times.
