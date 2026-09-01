# Manjok Tour — manjoktour website

Static one-page site for **Manjok Tour (만족 투어)**, private vegan guided tours of Seoul.
No build step, no dependencies — `index.html` is the whole site.

Live at: https://vegantour.github.io

## Files

| File | What it is |
|---|---|
| `index.html` | The entire site — HTML, CSS and JS in one file |
| `og.png` | Link-preview image (1200×630) for KakaoTalk, Instagram, WhatsApp, X |
| `favicon.png` / `apple-touch-icon.png` | Browser tab and iOS home-screen icons |
| `site.webmanifest` | Lets the site be saved to a phone home screen |
| `robots.txt`, `sitemap.xml` | Search-engine basics |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

## Before you send the link to anyone

These are placeholders. Search `index.html` for each and replace it.

1. **Prices** — `₩120,000`, `₩230,000`, `₩135,000`, `From ₩45,000`.
   Also update the same numbers in the `application/ld+json` block in `<head>`,
   which is what Google reads.
2. **Email** — `hello@manjoktour.com` appears in three places: the booking sidebar,
   the footer, and the `EMAIL` variable near the bottom of the `<script>` block.
3. **KakaoTalk / Instagram** — `@manjoktour` in the booking sidebar and footer.
4. **Payment and cancellation terms** — the FAQ says 30% deposit, free cancellation
   to 72 hours, under-6s free and 7–12s half price. Confirm these are what you want.
5. **Restaurant line-up** — the names under "Where we eat" were researched, not
   visited for this build. Check each one is still open and still vegan before a guest
   sees the list.

## How bookings reach you

The form does not send anything by itself — there is no server. It formats the
request, gives it a reference number (`MJ-260901-4821`), and offers the guest a
**Copy request** button and an **Open in email** link.

When you want real inbox delivery, the smallest change is a form service:
sign up at [Formspree](https://formspree.io) or [Web3Forms](https://web3forms.com),
then add `action="https://formspree.io/f/YOUR_ID" method="POST"` to the
`<form id="bookForm">` tag. Everything else keeps working.

## Editing

Open `index.html` in any editor. The design tokens are the first block of CSS —
change `--pine`, `--persimmon` or `--paper` there and the whole site follows.

## Adding photos

Drop images into this folder and reference them relatively, e.g.
`<img src="bukchon.jpg" alt="Bukchon hanok rooftops">`.
Keep each one under about 300 KB so the page stays fast on hotel wifi.
