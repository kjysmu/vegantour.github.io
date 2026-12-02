# Manjok Tour — manjoktour website

Static one-page site for **Manjok Tour (만족 투어)**, private vegan guided tours of Seoul.
GitHub Pages serves the HTML and its locally hosted photographs, logo, fonts and stylesheet directly.

Live at: https://vegantour.github.io

## Files

| File | What it is |
|---|---|
| `index.html` | Bilingual content, structured data and browser interactions |
| `assets/` | Stylesheet, bowl-and-leaf logo, responsive WebP photographs and licensed fonts |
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

## Experiences and enquiries

The subway food tour links Anguk and Itaewon with a change at Yaksu. The vegan Korean home meal
includes a sample menu. Four other private tours are under “Explore four more private tours.”
Each booking link selects its experience in the form. A guest can enter an exact date or a flexible
travel window, and can add allergies, access needs and a second date. The guide replies by email with
the itinerary, group price and booking terms.

## What is on the page

- The subway diagram shows the stations, transfer and restaurant links. Four more route
  controls display the walking itineraries on a map of central Seoul.
- The opening scene, food experiences and Korean phrase guide use real photographs. Credits and source licences are in the page footer.
  The four city-tour cards can also display the photographs listed below.
- **English / 한국어 toggle** in the top bar. The whole page switches, and the choice is
  remembered on that visitor's device. English stays the default, which is what Google reads.
  Booking requests always arrive in your inbox **in English**, even from a Korean-mode guest.
- **Mobile**: a proper menu behind the ☰ button and a booking bar that appears after the introduction and steps aside at the form.
- **FAQPage structured data** generated from the FAQ on the page, so Google can show the
  questions expanded in search results. Edit an answer and the schema follows automatically.

## Editing

The design tokens in `assets/site.css` control colour, typography and layout.

**Changing text**: every translatable element carries a `data-i18n="…"` attribute, and the
Korean lives in the `I18N_KO` object near the top of the `<script>` block. If you edit an
English sentence, edit its Korean twin by the same key, or the two languages drift apart.

## Adding photos
Drop image files in `photos/` with these exact names. **The site checks for each file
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
| `guide.jpg` | Your guide section, next to the guide’s introduction |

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

## Published photography

The opening photograph shows a temple-food table in Insadong. The two food experiences use a
street in Bukchon and a home-style bowl of mountain-vegetable bibimbap. The ordering phrases
are accompanied by a pepper stall at Gyeongdong Market. The footer’s Photo credits panel links
each original, photographer and licence. Keep the attributions with copies and adaptations.
