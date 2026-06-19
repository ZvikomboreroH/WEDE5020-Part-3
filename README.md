# Bright Futures Academy — Website

Static HTML / CSS / JavaScript website.

## Pages
- `index.html` – Home
- `about.html` – About Us
- `mission.html` – Mission & Vision
- `programmes.html` – Programmes
- `impact.html` – Our Impact
- `gallery.html` – Photo gallery with filters & lightbox
- `enquiry.html` – Enquiry form (services / products / volunteering) with instant cost & availability response
- `donate.html` – Donation details
- `contact.html` – Contact form that compiles input into an email to `info@brightfutures.org`

## Added features
- **Search engine** in the header on every page (client-side, no backend needed) — see `js/main.js`.
- **Gallery** with category filters and a lightbox viewer — see `gallery.html`.
- **Enquiry form** with HTML5 + JavaScript validation, AJAX submission, honeypot anti-spam, rate-limit, and per-service cost/availability responses.
- **Contact form** with HTML5 + JS validation, AJAX submission, mailto fallback (recipient is hard-coded in `js/forms.js` as `RECIPIENT`).
- **Dark mode** toggle (persisted in localStorage), **Back to top** button.

## Page speed optimisations
- Native `loading="lazy"` and `decoding="async"` on all images (added by `main.js`).
- Width/height on hero/impact/donate images to prevent CLS.
- Scripts are loaded with `defer` so they never block rendering.
- One shared `style.css` and `js/main.js` — fully cacheable.
- `iframe` map uses `loading="lazy"`.

## Security measures
- **Content Security Policy** meta tag on every page restricting `script-src 'self'` and `img-src 'self' data:`.
- `X-Content-Type-Options: nosniff` meta tag.
- Strict referrer policy.
- Input **sanitisation** + validation client-side (`sanitize`, `isEmail`, `isPhone` in `js/forms.js`).
- Length caps + `maxlength` on every input.
- **Honeypot** hidden field to block bots.
- Submit **rate-limit** (3 s) to deter spam.
- External links / iframes use referrer policy.
- No inline event handlers; CSP-compatible.
- All user-provided text is escaped before being injected into the DOM (`escapeHtml` in `main.js`).

## SEO
- `robots.txt` and `sitemap.xml` included.
- Unique `<title>` and `<meta description>` per page.
- `<link rel="canonical">` on home.
- Single H1 per page; semantic landmarks.

## Hooking the contact / enquiry forms to a real backend
Both forms currently call `ajaxSimulate()` in `js/forms.js`. Replace it with a `fetch()` to your endpoint, e.g.:

```js
return fetch('/api/contact', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(payload)
}).then(r => r.json());
```

For a no-backend option you can also swap in a service like Formspree, Web3Forms, or FormSubmit — keep the same payload shape.

## Images
Drop your existing `images/` folder next to `index.html` (same names as before: `index.jpeg`, `impact.jpeg`, `donate.jpeg`, `contact.jpeg`, `program 1.jpeg` … `program 6.jpeg`). Placeholder names referenced in the HTML match your originals.

ST10490680 Hazel Bwanausi
