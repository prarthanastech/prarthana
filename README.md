# Ishta — Light Your Inner Path

A static, multi-page website for **Ishta**, a Hindu devotional community platform that connects
devotees, priests, temples, and scholars for virtual worship, rituals, and spiritual gatherings.

Built with plain **HTML, CSS, and JavaScript** — no build step, no dependencies. Themed in
saffron, turmeric, and sandalwood tones with temple, lotus, and diya motifs.

## Pages

| File | Page |
|------|------|
| `index.html` | Home |
| `about.html` | About (Vision, Mission, Purpose, Tagline) |
| `core-values.html` | Core Values (Bhakti, Sangha, Parampara, Sarvajan Hitaya, Sahabhagita, Atmavikas) |
| `features.html` | Interactive Features |
| `community.html` | Join the Sangha |
| `events.html` | Events + live countdown |
| `contact.html` | Contact form + info |

## Structure

```
Ishta/
├── index.html … contact.html   # 7 pages (shared header/footer markup)
├── css/styles.css              # design system + all styling
├── js/main.js                  # nav, scroll reveal, countdown, contact form
└── render.yaml                 # Render static-site blueprint
```

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
# Python
python -m http.server 8000
# then visit http://localhost:8000
```

## Deploy to Render

**Option A — Blueprint (uses `render.yaml`):**
1. Push this folder to a GitHub/GitLab repo.
2. In Render: **New → Blueprint**, select the repo. Render reads `render.yaml` and creates the static site.

**Option B — Manual:**
1. Render Dashboard → **New → Static Site**, connect the repo.
2. **Build Command:** *(leave empty)*
3. **Publish Directory:** `.`
4. Create — Render deploys on every push.

## Design notes

- **Palette:** saffron `#E8620A`, turmeric `#F2A900`, sandal `#E7D3AC`, maroon `#7A1E12`, ivory `#FFF8EC`.
- **Fonts:** Marcellus (headings) + Mukta (body), loaded from Google Fonts.
- **Motifs:** inline SVG lotus, diya lamps, temple silhouette, and ॐ — no external image files.

## Notes / next steps

- The contact form is front-end only (shows a thank-you message). Wire it to a backend or a form
  service (e.g. Formspree) to receive submissions.
- Phone number and social links are placeholders — replace before going live.
- The countdown on `events.html` targets `2026-07-29` (Guru Purnima); update `data-target` on the
  `#countdown` element for the next event.
