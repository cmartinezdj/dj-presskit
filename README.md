# C.DJ — Press Kit Website

A fast, single-page press kit for **C.DJ** (Cmartinezdj) — a Mexico City DJ playing House, Minimal & Tech House. Built as a plain static site: no framework, no build step.

**Sections:** Hero → Listen (SoundCloud sets) → About + Sound → Experience → Booking.

## Run locally

```bash
cd dj-presskit
python3 -m http.server 8000
# open http://localhost:8000
```

(Or just open `index.html` in a browser.)

## Project structure

```
dj-presskit/
├─ index.html        # all page markup
├─ styles.css        # design system (dark + orange) + layout + responsive
├─ main.js           # sticky nav, mobile menu, scroll-reveal
├─ images/
│  ├─ hero.png       # hero — DJ at the decks (cropped from the press-kit PDF)
│  └─ about.png      # about — DJ at the mixer (cropped from the PDF)
└─ assets/
   ├─ favicon.svg
   └─ CDJ-presskit.pdf   # downloadable press kit (linked in the Booking section)
```

## The 4 SoundCloud sets

The players embed these tracks from **soundcloud.com/cdfuckingj**:

| Label         | Track                                            | URL slug                          |
|---------------|--------------------------------------------------|-----------------------------------|
| Minimal       | Less is More / Minimal Sounds                    | `less-is-more-minimal-sounds`     |
| Minimal Tech  | It's Time to Move — Minimal Tech Party SZN       | `its-time-to-move-minimal-tech`   |
| Minimal House | Minimal House Balcony Set — Clean Beats, Dirty Grooves | `set1`                       |
| Dark Minimal  | Dancing w Drakula / Dark minimal                 | `kbogrooms01`                     |

To swap a set, edit the `src` of the matching `<iframe>` in `index.html` — change the
`url=https%3A//soundcloud.com/cdfuckingj/<slug>` part. The `color=%23f47b20` keeps the orange waveform.

## Updating content

- **Photos:** drop new images into `images/` and update the `src` in `index.html`. The hi-res
  controller + studio shots go here when they arrive (hero, about, and a future gallery).
- **Copy / bio / experience:** all plain text inside `index.html`.
- **Accent color / fonts:** change the CSS variables at the top of `styles.css` (`--accent`, `--font-display`, `--font-body`).

## Deploy (GitHub Pages)

1. Create a new repo on GitHub (e.g. `dj-presskit`) under the `cmartinezdj` account.
2. Push this folder:
   ```bash
   git add -A && git commit -m "C.DJ press kit"
   git remote add origin https://github.com/cmartinezdj/dj-presskit.git
   git push -u origin main
   ```
3. Repo **Settings → Pages → Source: `main` / root**. Live at
   `https://cmartinezdj.github.io/dj-presskit/` in ~1–2 min.
4. Custom domain (optional): add it under Settings → Pages and create a `CNAME` file.

## Notes

- Artist name **C.DJ**; personal handle **Cmartinezdj** (Instagram `@cmartinezdj`, email `cmartinezdj@gmail.com`).
- The SoundCloud account URL is still `soundcloud.com/cdfuckingj` — only the owner can rename it. The site never shows that handle as text (players display "C.DJ").
- All 4 sets are embedded (Minimal, Minimal Tech, Minimal House, Dark Minimal).
- YouTube link removed (old handle `@C.DfuckingJ`); re-add once the channel is renamed.
