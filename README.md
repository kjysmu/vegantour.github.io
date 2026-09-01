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
| `photos/` | Drop your photos here — see `photos/README.md` |

## How bookings reach you

The form posts straight to **kjysmu@gmail.com** through FormSubmit, so a guest
fills it in and you get an email. No account, no server, nothing to maintain.

**One step is still yours:** FormSubmit only starts delivering after the address is
confirmed. Open https://vegantour.github.io, send yourself one test request, and you
will get a "Confirm your email" message from FormSubmit — click the link in it and
the form is live for good. Do this before you send the site to anyone.

Two things worth knowing:

- **Your address is visible in the page source.** After you activate, FormSubmit gives
  you a random alias like `formsubmit.co/ajax/a1b2c3d4…`. Swap that in for
  `formsubmit.co/ajax/kjysmu@gmail.com` in `index.html` and the address is hidden
  from scrapers. Worth doing.
- **If sending ever fails**, the form does not lose the request. It falls back to the
  old behaviour — the guest gets the formatted text plus Copy and Open-in-email
  buttons, and a line explaining what happened.

There is also a hidden anti-spam field in the form. Bots that fill it in are dropped
silently, and real guests never see it.

## Placeholders that are still placeholders

The email is now real. These are not:

- **Prices** — `₩120,000`, `₩230,000`, `₩135,000`, `From ₩45,000`, in the page body
  **and** in the `application/ld+json` block in `<head>`.
- **KakaoTalk / Instagram** — `@manjoktour` in the booking sidebar and the footer.
- **Payment and cancellation terms** in the FAQ — 30% deposit, free cancellation to
  72 hours, under-6s free and 7–12s half price.
- **Restaurant line-up** — researched, not visited. Check each is open and still vegan.

## What is on the page

- **Illustrations** on the four tour cards — drawn in the brand palette, not photographs.
  They disappear on their own the moment you add the matching photo to `photos/`.
- **A route map** of central Seoul, projected from real coordinates. Four buttons switch
  which tour is drawn. Han River, Namsan and every neighbourhood sit where they actually are.
- **English / 한국어 toggle** in the top bar. The whole page switches, and the choice is
  remembered on that visitor's device. English stays the default, which is what Google reads.
  Booking requests always arrive in your inbox **in English**, even from a Korean-mode guest.
- **Mobile**: a proper menu behind the ☰ button and a booking bar fixed to the bottom of the
  screen, which steps out of the way once the form is in view.
- **FAQPage structured data** generated from the FAQ on the page, so Google can show the
  questions expanded in search results. Edit an answer and the schema follows automatically.

## Editing

Open `index.html` in any editor. The design tokens are the first block of CSS —
change `--pine`, `--persimmon` or `--paper` there and the whole site follows.

**Changing text**: every translatable element carries a `data-i18n="…"` attribute, and the
Korean lives in the `I18N_KO` object near the top of the `<script>` block. If you edit an
English sentence, edit its Korean twin by the same key, or the two languages drift apart.

## Adding photos
Drop image files in here with these exact names. **The site checks for each file
and only shows that slot once the file is really there** — so nothing looks broken
while the folder is half full, and nothing needs editing in `index.html`.

## Tour cards

| File | Appears on |
|---|---|
| `tour-palace.jpg` | Palace & Temple Table card |
| `tour-fullday.jpg` | Seoul, Fully Plant-Based card |
| `tour-night.jpg` | Night Crawl card |
| `tour-custom.jpg` | Build Your Own card |

Landscape, roughly 16:10. Anything close works — the site crops to fit.

## Your portrait

| File | Appears on |
|---|---|
| `guide.jpg` | Your guide section — it replaces the green 만 square |

Portrait orientation, roughly 4:5. This is the single most valuable photo on the
site: people book a person, not a company.

## Gallery

The whole "Seoul, as we walk it" section stays hidden until at least one of these
exists, then shows however many are there.

| File | Suggested subject |
|---|---|
| `gallery-palace.jpg` | A palace courtyard |
| `gallery-hanok.jpg` | A quiet hanok lane in Bukchon |
| `gallery-table.jpg` | A full table laid with banchan, shot from above |
| `gallery-temple.jpg` | A temple-food course |
| `gallery-market.jpg` | A street food market |
| `gallery-city.jpg` | Seoul from Namsan at dusk |

Landscape, roughly 3:2.

If you change what a photo shows, update its `alt` text in `index.html` too —
that is what a blind visitor hears and what Google reads.

## A shot list worth working through

1. **You, outdoors, mid-gesture** — pointing something out in Bukchon or ordering
   at a counter. Not a posed headshot. This one photo does more than the other ten.
2. **A whole table from directly above** — every small dish visible. This is the
   image that answers "but what would I actually eat?"
3. **Hands** — holding a skewer, pouring tea, splitting a dumpling. Close, warm.
4. **An empty hanok lane in morning light** — quiet, no crowd. Sells the pace of
   the tour more than a packed palace shot does.
5. **The guard changing at Gwanghwamun** — the one classic postcard image, so people
   recognise what they're buying.
6. **A temple-food course, seated, from eye level** — restrained, elegant, unmistakably
   not a salad.
7. **The city from Namsan at dusk** — the closing image of the day.
8. **Guests eating and laughing** — only with their explicit permission, and never a
   recognisable face without it.

## Before uploading

- Save as JPG, about 2000px on the long edge, under 300 KB each. Hotel wifi is slow
  and a slow site loses bookings.
- Shoot horizontal for everything except your portrait.
- Use photos you took yourself. Stock imagery of Seoul reads as stock imagery, and it
  quietly contradicts the whole promise of the site — that a real person who knows
  these places is taking you there.

