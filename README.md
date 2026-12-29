# NOVARA — Digital Creative Studio

A multi-page company website built with plain HTML, CSS and JavaScript for straightforward GitHub Pages or Vercel deployment.

## Public pages
- `index.html` — studio positioning, selected work and founder profile
- `services.html` — six service areas and delivery process
- `projects.html` — selected work, project status labels and filters
- `contact.html` — project inquiry form that opens a prefilled WhatsApp message
- `admin.html` — Supabase-authenticated project dashboard

## Identity and experience
- Light editorial visual system with navy and blue accents.
- Dedicated project-cover/logo presentation surfaces for contrast on white.
- Responsive navigation and layouts for desktop, tablet and mobile.
- Reduced-motion support and browser zoom remains enabled.
- Founder profile: Romany Garges, Founder & Lead Web Developer.

## Integrations
The supplied Supabase configuration, project data integration, and admin authentication are retained.
Only a public anon/publishable key belongs in `supabase-config.js`; never expose a service-role key.

## Production URL and Supabase Auth

Production website: https://novara-eight-roan.vercel.app/

In Supabase Dashboard → Authentication → URL Configuration:
- Set Site URL to `https://novara-eight-roan.vercel.app/`
- Add `https://novara-eight-roan.vercel.app/**` to Redirect URLs (or add the exact `https://novara-eight-roan.vercel.app/admin.html` redirect URL).
- Keep the existing Supabase Project URL and public anon/publishable key in `supabase-config.js`. The Vercel website URL is not a Supabase Project URL.

## Before public launch
- Confirm that the WhatsApp number and email are the intended NOVARA business contacts.
- Add the official Instagram/social profile URL when available.
- Verify each portfolio project's description, live status, and external links.
- Set the Supabase Auth Site URL and redirect URLs to the production domain.
- Add a custom domain and update canonical/OG URLs once the final domain is selected.

## Deployment
Upload the contents of this folder to the root of the GitHub repository, or deploy this folder with Vercel. For GitHub Pages, select the `main` branch and `/(root)`.
