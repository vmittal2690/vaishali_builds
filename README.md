# tinker and wander

The home page (tinkerandwander.com) for the small apps Vaishali Mittal builds with her daughter and for herself.

- `index.html`: the whole page (no build step)
- `images/`: app screenshots and the About photo
- `vercel.json`: serves each app under this domain
- `robots.txt`, `sitemap.xml`, `og.png`: search and link-sharing setup. Add new app pages to `sitemap.xml`.
- `trailer/`: source for the 30-second sizzle reel (not deployed; see `trailer/README.md`)

## The apps

Each app is its own Vercel project. This site forwards to them, the same way vaishalimittal.com does.

| Path | App | Vercel project |
|---|---|---|
| `/wonder` | Riya's Wonder Lab | `riyas-wonder-lab` |
| `/ramayana` | Riya's Ramayana | `riyas-ramayana` |
| `/ayu` | Ayu | `ayu` |
| (link out) | Anaaj | hosted on Lovable at anaaj.lovable.app |
| `/principles` | Riya's Principles | served from this repo (`principles/`) |

The old addresses on vaishalimittal.com (`/wonder`, `/ramayana`, `/ayu`) keep working; they are forwarded in that site's `next.config.mjs`.

## Riya's Principles

`principles/` is a static page, not a separate app. Its text and backgrounds are generated outside this repo
(`riya-principles/` next to this folder: edit `riya-principles.md` and the content in `build.py`, then run `python3 site.py`,
which rewrites `principles/index.html` and `principles/images/`).

## Updating

Edit `index.html`, commit and open a pull request. Merging to `main` redeploys the site.
