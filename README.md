# Dirt Stars — website (v2, multi-page)

A real multi-page site this time — 4 HTML pages sharing one stylesheet and one script file. No build step required.

## Files
- `index.html` — home (split hero, marquee, bento grid)
- `services.html` — all 4 services in a zigzag alternating layout, plus FAQ
- `gallery.html` — filterable masonry-style project gallery
- `contact.html` — quote form + service area/hours
- `style.css` — shared styles
- `script.js` — shared behavior (mobile menu, scroll reveal, FAQ accordion, gallery filter)

## What's different from a typical single-page site
- Fixed left **sidebar navigation** on desktop (collapses to a top bar + slide-out menu on mobile) instead of a top nav bar
- Asymmetric **split-screen hero** (not centered) with a diagonal two-color panel
- A scrolling **marquee ticker** of services
- A **bento grid** (mixed cell sizes) for the "why us" section instead of equal cards
- A **zigzag alternating layout** for the services page (image/text sides swap each row)
- A **masonry-style gallery** with mixed tile heights instead of a uniform grid

Color system: green `#72B11E` marks warm-season work (landscaping, equipment), blue `#2099C4` marks storm/cold-season work (roofing, snow removal), on a `#050505` background.

## Publish it on GitHub Pages

1. **Create the repo**
   GitHub → **+** → **New repository** → name it (e.g. `dirt-stars`) → keep **Public** → **Create repository** (don't initialize with anything).

2. **Upload the files**
   Click **uploading an existing file** → drag in **all 6 files** (`index.html`, `services.html`, `gallery.html`, `contact.html`, `style.css`, `script.js`, and this `README.md`) — the files themselves, not a folder → **Commit changes**.

3. **Turn on Pages**
   **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save.**

4. **Your live link** (ready in 1–2 minutes):
   `https://YOUR_USERNAME.github.io/dirt-stars/`
   Since it's multi-page, the other pages are at `/services.html`, `/gallery.html`, `/contact.html` off that same URL — the nav links handle this automatically.

## One-time step for the quote form

The form on `contact.html` uses [FormSubmit](https://formsubmit.co) to email submissions straight to `dirtstars24@gmail.com` — no server required.

- The **first** submission after the site goes live triggers an activation email to that inbox.
- Whoever owns that inbox needs to open the email and click **Activate** once.
- Do this yourself right after publishing, before sharing the link, so a real customer's first request doesn't get lost.

## Making changes later

Copy and content lives in each page's HTML file; shared look-and-feel lives in `style.css`. Edit and re-upload the specific file(s) that changed — you don't need to touch every file for a small edit.

## No reviews section — heads up

Yelp doesn't currently show any recommended reviews for this business, so testimonials were left out rather than invented. Send over real reviews (Google, Yelp, Facebook) whenever you have them and a matching section can be added.
