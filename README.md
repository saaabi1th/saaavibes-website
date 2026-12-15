# SAAA GROUP website (v4)

Static site for https://saaavibes.online. index.html is at the root. Clean URLs (/about, /work ...) are served by Cloudflare Pages from the .html files. Preview locally with `python3 -m http.server` (note: clean URLs like /about only work on Cloudflare Pages).

## Deploy: GitHub + Cloudflare Pages
1. Create a GitHub repository and upload everything in this folder (index.html at the root).
2. Cloudflare > Workers & Pages > Create > Pages > Connect to Git > choose the repository.
3. Framework preset: None. Build command: empty. Output directory: `/`. Deploy.
4. Pages project > Custom domains > add `saaavibes.online`.

## Make the contact form send real enquiries (Formspree, free plan)
1. Sign up at formspree.io with `saaabi1th@outlook.com` and create a new form. Copy the form ID from the URL (the part after `/f/`).
2. In `contact.html`, replace `YOUR_FORM_ID` in `data-endpoint="https://formspree.io/f/YOUR_FORM_ID"` with your ID.
3. Commit and deploy. Submit a test enquiry and confirm the email arrives (check spam; confirm Formspree's verification email first).
Until the ID is replaced, the form safely falls back to opening the visitor's email app.

## Google Search Console
1. Add a Domain property for `saaavibes.online` at search.google.com/search-console and verify with the DNS TXT record in Cloudflare DNS.
2. Sitemaps > submit `https://saaavibes.online/sitemap.xml`.
3. URL Inspection > request indexing for `/`, `/founder`, `/about`, `/services`, `/work`.
4. Add the website link to your Instagram, X and LinkedIn profiles. Rankings take time and cannot be guaranteed.

## Content to review
- Pricing inclusions in the Basic package are suggestions: edit the `INC` list or the pricing section text to match what you will really deliver.
- Work page: four concept projects with placeholder visuals. Replace each `.cov` block with an `<img>` screenshot when ready. Do not present them as client work.
- "Sabith Koyissan" appears in the founder page and Person structured data: confirm the spelling.
- No founder photo and no testimonials are included.
