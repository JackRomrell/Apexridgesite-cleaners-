# Apexridge Cleaning Website

Static HTML website for Apexridge Cleaning, a Colorado Front Range home cleaning company.

Live domain: https://www.apexridgecleaning.com/

## Canonical Pages

| Page | File |
|---|---|
| Home | `index.html` |
| About | `about.html` |
| Services | `services.html` |
| Service Area | `service-area.html` |
| What to Expect | `what-to-expect.html` |
| Contact | `contact.html` |
| Booking / Quote Form | `booking.html` |
| Paid / Ad Landing Page | `cleaning-quote.html` |

## Support Files

- `sitemap.xml` — XML sitemap of all canonical pages
- `robots.txt` — crawler rules and sitemap reference
- `404.html` — custom not-found page
- `favicon.ico` — multi-size browser tab icon (16/32/48px)
- `favicon-32x32.png` — 32×32 PNG favicon
- `favicon-16x16.png` — 16×16 PNG favicon
- `apple-touch-icon.png` — 180×180 iOS home-screen icon

## Launch Checklist

- [ ] Replace placeholder phone number
- [ ] Replace placeholder email if needed
- [ ] Connect HubSpot forms
- [ ] Confirm all image assets are uploaded
- [ ] Confirm canonical domain is correct
- [ ] Submit sitemap to Google Search Console
- [ ] Test all internal links after deploy
- [ ] Test forms after HubSpot integration
- [ ] Test mobile navigation
- [ ] Test sticky mobile CTA
- [ ] Test 404 page

## Deployment Notes (GitHub / Vercel)

- Keep all HTML files in the repository root unless routing is changed.
- Keep image assets in the root if the HTML references root-relative or same-folder image paths.
- Do not rename image files unless HTML paths are updated.
- Upload `sitemap.xml` and `robots.txt` to the root.
- Upload `favicon.ico`, `favicon-32x32.png`, `favicon-16x16.png`, and `apple-touch-icon.png` to the root — every page's `<head>` already references them by relative path.
