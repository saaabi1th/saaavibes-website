# SAAA GROUP Website — Redesign (light, animated)

## Included
- `index.html` — Home
- `about.html` — About SAAA GROUP
- `services.html` — Services
- `founder.html` — Founder profile
- `work.html` — Portfolio status
- `contact.html` — Enquiry page
- `assets/style.css` and `assets/site.js`

## Important before publishing
1. This is a static multi-page first build. It does not update `saaavibes.online` automatically.
2. The enquiry form currently opens the visitor's email application with a prepared message to `saaabi1th@outlook.com`. It does not store enquiries, send automatically, or generate a tracking ID.
3. To enable automatic submissions, confirmation emails and tracking, connect a secure backend/email service and test it. Do not put private API keys or passwords in front-end HTML/JavaScript.
4. The Founder page currently has a portrait placeholder. Add the approved founder photo file and update that section before public launch.
5. The Work page intentionally does not show the old sample projects as completed client work.
6. The previous source included Firebase configuration fields that were blank and a client-side admin vault/passcode flow. These have not been carried into this build; public-facing admin authentication must be implemented securely on a server if needed.
7. Review all wording, services, social links and contact details before publishing.

## Deploy
Upload the contents of this folder to the website's hosting public web directory, preserving the `assets` folder and the HTML filenames. Configure the host to serve `index.html` as the default page.

## Redesign notes
- Light modern theme with animated hero, marquee, bento cards, tilt, magnetic buttons and scroll progress. Reduced-motion is respected.
- Founder photo is still a placeholder: replace the `.portrait` block in `founder.html` with an `<img>`.
