# North Point Clinical Services Website

A responsive, accessible marketing site for North Point Clinical, built with semantic HTML5, Tailwind CSS, and vanilla JavaScript. No build step required to preview.

Files:
- `index.html` - main site (hero, about, services, why, mission/vision, contact)
- `privacy.html` - Privacy Policy page (linked from the footer)
- `logo.png` - your logo (you add this; see below)

## Run it

Double-click `index.html`, or serve the folder:

```bash
cd north-point-clinical
python3 -m http.server 8000
# open http://localhost:8000
```

## 1. Add your logo (required)

Save the North Point Clinical logo into this folder as **`logo.png`**. It is used in the navigation bar, the footer, and as the browser favicon automatically. Until the file exists, a text wordmark shows as a graceful fallback (so nothing looks broken).

- Recommended: a transparent-background PNG (or swap the references to `logo.svg` if you have vector).
- For a crisp favicon, a square version helps; a wide logo still works.

## 2. Activate the contact form (EmailJS)

Form submissions are delivered with **EmailJS**. The destination inbox is set inside the EmailJS template, so the email address never appears anywhere on the website or in its source.

1. Create a free account at https://www.emailjs.com and add an **Email Service** (connect the inbox that should receive inquiries).
2. Create an **Email Template**. In the template's "To" field, put the destination inbox. Use these variables in the template body:
   `{{from_name}}`, `{{company}}`, `{{from_email}}`, `{{phone}}`, `{{service}}`, `{{message}}`
   (Tip: set "Reply To" to `{{from_email}}` so you can reply directly.)
3. Copy your **Public Key** (Account), **Service ID**, and **Template ID**.
4. In `index.html`, near the bottom, replace the three placeholders:
   ```js
   const EMAILJS_PUBLIC_KEY  = 'YOUR_PUBLIC_KEY';
   const EMAILJS_SERVICE_ID  = 'YOUR_SERVICE_ID';
   const EMAILJS_TEMPLATE_ID = 'YOUR_TEMPLATE_ID';
   ```

Until these are filled in, the form validates input and shows a friendly "not accepting messages yet" notice instead of silently failing. Once configured, it sends, shows a loading state, then a success confirmation.

## Visual style

Images use a custom, on-brand abstract graphic system (clinical/monitoring/regulatory motifs in the brand blue) rather than stock photography, for a consistent look that never breaks. To use licensed photography instead, replace the `.viz` panels in the hero and About sections with `<img>` elements at roughly 1100x1180 (hero) and 1000x820 (About), and apply a brand-blue overlay for visual consistency.

## Production notes

- **Tailwind** loads via CDN for instant preview. Compile and purge for a smaller production bundle.
- **Fonts** (Outfit, Inter) load from Google Fonts; self-host with `@font-face` + `font-display: swap` for best performance and privacy.
- Update the `og:url`, `og:image`, and `canonical` URLs in `<head>` to your real domain before launch.

## Design system

- Single locked accent: steel blue (`brand-600 #0d557a`) from the logo.
- Light theme across the whole page (footer is a dark band within the same blue/neutral family).
- One soft radius scale, Phosphor icons, Outfit display + Inter body.
- Responsive (`sm 640 / md 768 / lg 1024`), accessible focus states, reduced-motion support, entrance-only animations.
