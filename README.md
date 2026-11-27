# Tech by Dimitri — brand assets

Public, hotlinkable copies of the TbD logo and Dimitri's headshot, for email signatures,
profiles, directories and anywhere else that asks for an image URL.

**This repository is public.** Everything here is world-readable. Internal material —
the brand guide, client work, pricing — does not belong in it.

Files under `logo/` are the supplied logos with transparent canvas padding trimmed.
The **symbol has never been redrawn, recolored or re-spaced** and is byte-identical to
the original artwork. The **lettering** was recolored once, on 2026-11-27, to bring it
onto the brand's documented values — see "Colors" below.

## Which file to use

| Need | File |
|---|---|
| Logo, too small for the tagline to read | `logo/tbd-mark-color.png` (the emblem) |
| Logo, 320px wide or more | `logo/tbd-lockup-horizontal-navy.png` |
| Logo on a dark background | `logo/tbd-lockup-horizontal-white.png` |
| Tall or square slot | `logo/tbd-lockup-stacked-navy.png` |
| Tall or square slot, on a dark background | `logo/tbd-lockup-stacked-white.png` |
| Avatar, app icon, favicon | `logo/tbd-badge-circle.png` |
| Profile photo | `headshot/dimitri-petit-frere.png` |
| Profile photo, pre-rounded | `headshot/dimitri-petit-frere-circle.png` |

### Which lettering

The lettering follows the background, and this is a contrast requirement rather
than a preference: the white lettering is invisible on a light background, and
the navy lettering is 1.6:1 on a dark one. The symbol (`tbd-mark-color.png`) and
the badge (`tbd-badge-circle.png`) are full color and correct on either.

The symbol's inner separator is a knockout — it is transparent and shows whatever
sits behind it. That is intended; do not fill it.

## Colors

| Element | Value |
|---|---|
| Lettering on a light background | **#0a2540** — Wordmark Navy |
| Lettering on a dark background | **#f7fefe** — Clean Room |
| Symbol | Deep Slate #005079, Ignition Red #fc5437, Solar Flare #fc8b34, with a diagonal shade |

Wordmark Navy is the brand's eighth color, documented 2026-11-27. It belongs to
the logo artwork alone and is not a text, surface or action color.

Corrected on 2026-11-27: the lettering had carried **#092342** in the 2000px
files and **#0a2540** in the 1200px ones, and the reversed lettering **#f6f9fc**
rather than Clean Room. Both were standardized. File names and pixel dimensions
are unchanged, so existing links keep working.

### Minimum size

Brand Guide v4.0 §04 sets the floor: a full lockup is at least **90px wide on screen**
and **25mm wide in print**, and "use the emblem alone if the lockup cannot remain
legible."

That legibility clause is the one that bites. The lockups carry the "Every Business
Needs a Hero" tagline at roughly 1/40th of the artwork width, so it stops being readable
at around **320px** — well above the stated floor. Use `tbd-mark-color.png` (the emblem)
below that; the wordmark is usually already present as live text next to it.

For favicon and app-icon contexts the guide calls for the emblem alone, centered in a
square field, previewed at 16, 32 and 48px.

## `signature/`

Pre-sized at 2× for email signatures, so they stay sharp on retina screens. Set the
displayed width/height to half the pixel dimensions.

| File | Pixels | Display at |
|---|---|---|
| `signature/tbd-mark-112.png` | 90×112 | 45×56 |
| `signature/tbd-lockup-horizontal-navy-640.png` | 640×118 | 320×59 |
| `signature/dimitri-headshot-168.png` | 168×168 | 84×84 |

The headshot is pre-cropped to a circle with transparent corners. Outlook ignores
`border-radius`, so a round avatar has to be baked into the file.

## URLs

Replace spaces with `%20`. Both of these serve the same file:

```
https://raw.githubusercontent.com/techbydimitri/tbd-brand-assets/main/<path>
https://cdn.jsdelivr.net/gh/techbydimitri/tbd-brand-assets@main/<path>
```

`raw.githubusercontent.com` is not a CDN and GitHub makes no promises about it as an
asset host. Prefer the jsDelivr form for anything that has to keep working — a signature
on every outgoing email, say.

## Root files

`Black Horizontal.png`, `White Horizontal.png`, `Black Sqaure.png`, `White Sqaure.png`
are the original 2026-04-04 uploads, kept at their original paths because existing
links may point at them. They carry the same 2026-11-27 lettering correction as
everything else, so a link to one of them does not serve stale artwork. New work
should still use `logo/`.
