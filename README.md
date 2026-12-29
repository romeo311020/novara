# NOVARA — Digital Creative Studio

A multi-page company website based on the supplied original portfolio project.
Built with plain HTML, CSS and JavaScript to keep deployment simple and low-cost.

## Pages
- `index.html` — company homepage
- `services.html` — services
- `projects.html` — selected work
- `contact.html` — project inquiry form
- `admin.html` — Supabase-protected project dashboard

## Responsive work
The layout includes dedicated tablet and mobile breakpoints, a collapsible mobile navigation, stacked service/project/contact layouts, accessible touch targets, and reduced-motion handling. Browser zoom is not disabled.

## Integrations
The original Supabase project settings, project table integration, and admin authentication are retained. Keep only a public anon/publishable key in `supabase-config.js`; never expose a service-role key.

## Before publishing
- Confirm that the WhatsApp number and email are the correct official NOVARA contacts.
- Replace the Instagram destination with the actual company account.
- Review project descriptions, status, and links for accuracy.
- Set the Supabase Auth Site URL and redirect URLs to the production domain.

## Deployment
Upload the contents of this folder to the root of the GitHub repository, or deploy the folder with Vercel. For GitHub Pages, select the `main` branch and `/(root)`.
