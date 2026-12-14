# SAAA GROUP website (v3: light, animated)

Static site for https://saaavibes.online. Root contains index.html. Pages use clean URLs (/about, /services, /founder ...), which Cloudflare Pages serves automatically from the .html files. Preview locally with `python3 -m http.server` inside this folder (opening files by double-click will not load assets).

## Deploy: GitHub + Cloudflare Pages
1. Create a GitHub repository and upload everything in this folder (index.html must be at the repository root).
2. Cloudflare dashboard: Workers & Pages > Create > Pages > Connect to Git > pick the repository.
3. Framework preset: None. Build command: leave empty. Output directory: `/` (root). Deploy.
4. Pages project > Custom domains > add `saaavibes.online` and follow the DNS steps.

## Google Search Console
1. Open search.google.com/search-console and add a Domain property for `saaavibes.online` (verify with the DNS TXT record Google gives you in Cloudflare DNS).
2. Sitemaps > submit `https://saaavibes.online/sitemap.xml`.
3. URL Inspection > paste `https://saaavibes.online/` > Request indexing. Repeat for /founder and /about.
4. Keep your LinkedIn profile linking to the website. Indexing and ranking take time and cannot be guaranteed.

## What is included
Unique title, description, canonical and Open Graph/Twitter tags on every page; Organization, WebSite, Person and Service structured data (no registration, awards, clients or testimonials are claimed); sitemap.xml; robots.txt; descriptive image alt text; crawlable footer and nav links.

## Needs configuration before it is real
- **Enquiry form:** frontend only. It validates, creates a device-side reference ID and opens the visitor's email app. It does not send, store or track enquiries. For that you need a backend (for example a Cloudflare Pages Function with an email service and a D1 database). Keep keys in Cloudflare environment variables, never in front-end code.
- **Founder photo:** `assets/img/sabith-founder.jpg/.webp` (replace to change).
- **Content to confirm:** Future Vision directions are placeholders for plans, edit to match your real plans. Add portfolio items only when real, labelled as concept or client work.
