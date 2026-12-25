# Contributing to The Wallpaper Collection

Thanks for wanting to add to the museum. Three ground rules: **no subfolders**, **no duplicates**, and **no phone screenshots or social-media assets** in the annual folders.

## Folder layout — one level, always

Every shelf is a **single top-level folder that contains images directly**. No subfolders, not even "just this once".

```
The Wallpaper Collection/
├── 2026 Wallpaper/          ← images live here
│   ├── ferrari-296-gt-7680x2160.jpg
│   └── …
├── Phone Wallpapers/
│   └── …
├── Tablet Wallpapers/
│   └── …
└── README.md
```

**Why:** the macOS wallpaper pane only reads the folder you select — it does not recurse. A subfolder is invisible to it, and to Windows slideshow and most wallpaper tools. The same rule keeps `ls`, globs and archives simple.

- New work goes into an **existing shelf**.
- A genuinely new lane earns a **new top-level folder** — discussed in an Issue first.
- Never add `Foo/Bar/` to an existing shelf; flatten it.
- `python3 scripts/stats.py --check` fails if a subfolder appears, so a stale nesting is caught before merge.

## What belongs where

| Folder | Put here | Don't put here |
|--------|----------|----------------|
| `20xx Wallpaper/` | Desktop wallpaper art for that year | Phone / tablet / ultrawide-only editions, avatars, logos, press kits |
| `Phone Wallpapers/` | Portrait phone wallpapers (iPhone, Android, Artemis II, GTA VI `_phone` cuts, misc) | Desktop, tablet or ultrawide masters |
| `Tablet Wallpapers/` | Explicitly iPad / tablet-labelled editions (GTA VI `_tablet` cuts, YTECHB iPad, Stokes `_iPad` HEIC, other iPad originals) | Desktop masters or phone-only images merely because they are vertical |
| `Social Assets/` | Avatars, social banners, brand press kits | Anything you would actually set as a wallpaper |
| `Ultrawide Wallpapers/` | Anything ≥ 2.05:1 and ≥ 2560×1000, including GTA VI `_ultrawide` cuts | 16:9 desktop art |
| Thematic vaults (`GTAVI_Artwork_Wallpapers`, `BugattiDestrier`, `Texture`, …) | Subject-specific desktop/neutral editions and companion originals | Explicit device-labelled variants, which belong in the matching device lane |

## Quality bar

- **Desktop wallpapers:** at least **1920 px on the long edge**; 2560 px+ preferred. Anything below 1080p needs a reason.
- **Phone / tablet wallpapers:** at least 1200 px on the long edge.
- No visible compression artifacts, no watermarks, no screenshot UI chrome.
- Prefer the **largest original** you have; don't upscale.

## Naming

```
<subject>-<width>x<height>.<ext>      e.g. ferrari-296-gt-3440x1440.jpg
```

- Lowercase file extensions (`.jpg`, `.webp`, `.png`).
- No trailing spaces before the extension.
- Keep photographer attribution when the source provides it (`*-unsplash.jpg`).
- When a sub-theme matters, put it **in the filename**, not in a folder (`Cyberpunk2077_Wallpapers_Arasaka_3840x2160_EN.webp`).
- Spaces are tolerated in legacy files, but new files should use hyphens.

**Imported sets keep their shipped filenames.** When a whole drop arrives with its own naming scheme, keep it as-is — the set stays traceable to its source, and the size hint lives in the suffix. The naming rule above applies to new files you add yourself. When a set has explicit device cuts, leave the filenames unchanged and file each cut in its device lane: `GTAVI_Artwork_Wallpapers/Jason_Lucia_Rooftop_ultrawide.jpg` belongs in `Ultrawide Wallpapers/`, its `_phone` companion in `Phone Wallpapers/`, and its `_tablet` companion in `Tablet Wallpapers/`. The non-device masters stay in the thematic vault.

## Formats

- **JPG** for photographic wallpapers (quality ≥ 90).
- **WebP** for flat/gradient/illustration art — the repo stores those as WebP q92; PNG is no longer used for new additions unless the image needs lossless alpha.
- **HEIC** only for Apple-native sets; add a note in the folder if Windows users need `scripts/heic2jpg.sh`.

## Before you open a PR

```bash
python3 scripts/stats.py          # does the collection still add up?
python3 scripts/stats.py --check  # README numbers + flat layout in sync?
```

- **No subfolders.** If a path looks like `Shelf/Sub/`, flatten it before opening the PR.
- Run a duplicate check: identical files are rejected (the same artwork in two years is not a feature).
- Keep the README numbers in sync — run `python3 scripts/stats.py --check` before opening a PR.
- One logical change per PR: new pack, reorganization, or docs — not all three.

## Rights

Only contribute images you have the right to redistribute. By opening a PR you confirm the file may be hosted publicly in this repository; the original rights holder keeps all rights to the artwork.
