# Joshna Portfolio

Static site (HTML/CSS/vanilla JS) + small API server.

| Part | Service |
|---|---|
| Static site | Cloudflare Pages |
| API server (`server/`) | Fly.io |
| Database | Supabase (Postgres) |
| Auth | Better Auth (admin sign-in, runs on the Fly.io server) |
| Analytics | Google Analytics 4 |

## Before launch (placeholders to replace)
1. LinkedIn URL: currently `https://www.linkedin.com/JOSHNA%20THOTAPALLI`. Real profile links look like `linkedin.com/in/your-name`, so copy yours from LinkedIn and replace it in all `.html` files.
2. Project GitHub and demo links: `projects.html` (`data-placeholder` buttons), plus a screenshot in `assets/images/`.
3. `js/script.js`: set `API_URL` (your Fly.io URL) and `GA_ID`.

## Deploy
1. **Supabase**: create a project, run `server/schema.sql` in the SQL editor. Copy the project URL, service-role key and the Postgres connection string.
2. **Fly.io** (from `server/`): `fly launch --no-deploy`, then
   `fly secrets set SITE_URL=https://YOUR-SITE.pages.dev PUBLIC_URL=https://YOUR-APP.fly.dev DATABASE_URL=... SUPABASE_URL=... SUPABASE_SERVICE_KEY=... BETTER_AUTH_SECRET=$(openssl rand -hex 32) ADMIN_EMAIL=tjoshna12@gmail.com`, then `fly deploy`.
3. **Better Auth tables**: run `npx @better-auth/cli migrate` once with `DATABASE_URL` set.
4. **Create your admin account**: POST `/api/auth/sign-up/email` once with your ADMIN_EMAIL, then disable sign-up (`disableSignUp: true` in `server/index.js`) and redeploy. Only that email can read `/api/messages`.
5. **Cloudflare Pages**: connect the repo, build command empty, output directory `/` (project root). Update `SITE_URL` if the domain changes.

Until the server is connected, the contact form says so and points to email. It never claims a message was sent.

## Admin inbox
Open `/admin.html` (not linked in the menu) and sign in with the account you created in step 4. It lists contact messages from Supabase.
Browsers increasingly block cross-site cookies, so for reliable sign-in put the site and API on the same parent domain (for example `joshna.dev` on Cloudflare and `api.joshna.dev` on Fly.io) and set `SITE_URL` and `API_URL` to match.
