# mlbb-assets-leagues

Per-league identity art — **team logos and player photos** — served over jsDelivr
to the MLBB stats sites.

## Why this repo exists, and what the split rule is

`mlbb-tool` is the original asset repo and it is **at jsDelivr's 50 MB package
cap** (51.7 MB of tracked files, still serving, with no headroom). Adding a
league's logos and photos to it meant pushing further over a limit it had already
crossed.

So assets are split by *kind*, not by league:

| repo | holds | why |
|---|---|---|
| `mlbb-tool` | hero art, items, skills, runes, roles, maps, icons | the same rows for every league — one copy, shared |
| **this repo** | `teamlogo/`, `playerimage/` | different per league, and the part that grows every season |

**The rule: game art in `mlbb-tool`, identity art here.** A new league adds files
here and never touches `mlbb-tool`.

This repo starts at ~3 MB against the same 50 MB cap, so it has room for roughly
fifteen more leagues before the question comes back.

## Naming — it is not a convention, it is what the code requests

The frontend builds these URLs in `mpl-ph-s17/lib/images.js`. Filenames must
match exactly; **jsDelivr is case-sensitive**, and a miss renders a neutral
placeholder rather than an error.

```
img.team(code)   -> teamlogo/<code lowercased, spaces->_, other chars stripped>.png
img.player(name) -> playerimage/<roster name exactly>_FRONT.png
```

`<roster name>` is `players.player_name` / `intl_players.player_name` for that
tournament — the roster spelling, not a display name and not an uppercase
variant. Names containing a space or a dot are fine (`AMY H4CK_FRONT.png`,
`7DICE._FRONT.png`); the code URL-encodes them.

## Format

Match what is already served, or the new files will look out of place beside it:

- **player photos** — 512x512, PNG, 8-bit palette with transparency, 40-60 KB.
  The palette step is what does the work: a 512x512 RGBA photo is ~300 KB, the
  same image as an 8-bit palette is ~47 KB.
- **team logos** — transparent PNG, ideally ~512 px on the long side. They are
  rendered against a DARK background and there is no light-mode fallback.

## Current contents

MSL Thailand (tournament 5): 10 team logos, 64 player photos.

Nine of the ten MSL TH logos are only ~50 px tall, because that is the size they
were supplied at. They are honest at the 18-28 px the site uses most of the time
and soft at the few places rendering 44-64 px. Replace them if better art turns
up — same filenames, no code change.

## Which deployment reads this repo

`NEXT_PUBLIC_ASSET_BASE` in the frontend. Unset means `mlbb-tool`, which is why
MPL PH is unaffected; the MSL Thailand Vercel project points it here.
