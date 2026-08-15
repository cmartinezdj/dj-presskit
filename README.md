# C.DJ — Press Kit Website

A fast, single-page press kit for **C.DJ** (Cmartinezdj) — a Mexico City DJ playing House, Minimal & Tech House. Built as a plain static site: no framework, no build step.

**Sections:** Hero → Listen (SoundCloud set) → About + Sound → Experience (Residencies + Past bookings) → Latest pics → Booking.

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
│  ├─ hero.jpg       # hero — DJ at the decks, full frame (film borders trimmed off hero.png)
│  ├─ hero-1100.jpg  # smaller hero for narrow screens (srcset)
│  ├─ hero-blur.jpg  # 64px blurred copy — fills the letterbox edges behind the hero
│  ├─ hero.png       # original scan, kept as the source for hero.jpg
│  ├─ about.jpg      # about — DJ at the mixer (cropped from the PDF)
│  └─ pics/          # Latest pics gallery (pic-1 portrait, pic-2 + pic-3 landscape)
└─ assets/
   ├─ favicon.svg
   └─ CDJ-presskit.pdf   # downloadable press kit (linked in the Booking section)
```

## The SoundCloud set

One player, embedding this track from **soundcloud.com/cdfuckingj**:

| Label        | Track                                       | URL slug                        |
|--------------|---------------------------------------------|---------------------------------|
| Minimal Tech | It's Time to Move — Minimal Tech Party SZN  | `its-time-to-move-minimal-tech` |

Three other sets used to be embedded and were removed — SoundCloud no longer resolves their
slugs (deleted or set to private), so the players came up empty:
`less-is-more-minimal-sounds`, `set1` (Balcony Set), `kbogrooms01` (Dancing w/ Drakula).

To add a set back, copy the `<article class="set">` block in `index.html` and change the
`url=https%3A//soundcloud.com/cdfuckingj/<slug>` part. Check a slug first with:

```bash
curl -s "https://soundcloud.com/oembed?format=json&url=https%3A//soundcloud.com/cdfuckingj/<slug>"
```

An empty response means the track won't embed. The `color=%23f47b20` keeps the orange waveform,
and `visual=true` is what makes the single set render as the large artwork player.

## Updating content

- **Photos:** drop new images into `images/` and update the `src` in `index.html`. Gallery shots
  go in `images/pics/` — resize them to ~1300px on the long edge before committing.
- **Gallery layout:** the `.pics` grid uses a `.907fr 1fr` column split tuned to the current three
  photos' aspect ratios, so both columns end level with no cropping. Swapping in photos with
  different proportions means retuning that ratio in `styles.css`.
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
- One set is embedded (Minimal Tech). The other three slugs stopped resolving — see above.
- Experience is split into **Residencies** (La Embajada, Pamplona) and **Past bookings**.
  Add a year to a booking with `<span class="xp__year">2024</span>` inside the card.
- YouTube link removed (old handle `@C.DfuckingJ`); re-add once the channel is renamed.
