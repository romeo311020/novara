# NOVARA — Digital Creative Studio

Company website rebuilt from the former personal portfolio using plain HTML, CSS and JavaScript.

## Pages
- `index.html` — NOVARA company landing page
- `projects.html` — selected work and project showcase
- `services.html` — company services
- `contact.html` — project inquiry form (opens WhatsApp)
- `admin.html` — Supabase-protected project dashboard

## Existing integrations
The original Supabase project configuration, project database, authentication, and project publishing workflow are retained. Review `supabase-config.js` before publishing and keep only the public anon/publishable key in browser code. Never expose a service-role key.

## Publish
Upload the contents of this folder to the root of the GitHub repository, then configure GitHub Pages to deploy from `main` and `/(root)`. Vercel can also deploy this static project.

## Before launch
- Replace the WhatsApp number and contact details with official NOVARA business contacts.
- Replace personal social links with company social accounts.
- Review all portfolio projects and label concepts or work-in-progress items accurately.
- Add confirmed team members only; do not publish fictional staff profiles.
- Set Supabase Auth Site URL and allowed redirect URLs to the final production domain.
