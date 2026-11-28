# Nestora

A responsive hostel website for students and working professionals in Calicut, Kerala, designed with women residents in mind.

## Website

Custom domain: https://hostels.zedqhub.com

GitHub Pages source: `main` branch, repository root. The `CNAME` file declares the custom domain. Cloudflare is configured with a DNS-only CNAME for `hostels` pointing to `anoopvalsan.github.io`. The custom domain is verified, its certificate is active, and HTTPS enforcement is enabled.

## Run locally

```sh
python3 -m http.server 4173
```

Open http://localhost:4173. No build step or dependencies are required.

## Included

- Responsive layouts and reduced-motion support
- Four-sharing, twin-sharing, and single room tabs, with keyboard navigation
- Wi-Fi, hot water, drinking water, furnished rooms, housekeeping, laundry facilities, study-friendly spaces, and shared living areas
- Gallery lightbox, FAQs, mobile navigation, privacy dialog
- Browser-local enquiry planner with room preferences and copy action
- Original SVG house mark and CSS coastal illustration

## Content and enquiry handling

Prices and phone numbers are intentionally omitted. The hostel’s exact address and public contact details are not supplied. The enquiry planner does not send requests or confirm bookings. It prepares a message the visitor can copy, and states this clearly. Connect an approved contact channel before offering live enquiries.

Interior and lifestyle photographs are illustrative Unsplash and Pexels images, not verified photographs of Nestora. Replace them with actual property photography when available. Google Fonts supplies Manrope and DM Sans. No analytics, cookies, server-side data collection, or payment integrations are added.

## Validation

JavaScript syntax check; desktop and mobile browser review; room tabs; keyboard navigation; gallery dialog; enquiry preparation; mobile navigation; image loading; no horizontal overflow at 390px.

## Visual refresh

The palette uses teal, mint, coral, sunflower yellow, lilac, and peach. A consistent inline SVG icon set replaces decorative text symbols. Buttons, gallery photos, amenity cards, room tabs, and FAQ rows have hover feedback and shadows. One-shot scroll entrances, room transitions, a floating house badge, and coastal wave animations respect reduced-motion preferences.

Room imagery shows ordinary shared accommodation and student living, not luxury hotel suites. Illustrative sources include Marcus Loke’s hostel room (Unsplash), sakana’s student study space (Unsplash), and Ahmet ÇÖTÜR’s simple twin room (Pexels photo 28054887). These are not photos of Nestora.
