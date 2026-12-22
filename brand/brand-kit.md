# YerayTC — Brand Kit

**Brand:** YerayTC
**Tagline:** Technology that works for you / Tecnología que trabaja para ti
**Contact (public):** yeraytrujillocastro@gmail.com (portfolio + LinkedIn only)
**Web:** yeraytc.dev

## Palette

| Use | Hex |
| --- | --- |
| Space base | `#07050F` |
| Ink (light text) | `#F5F2FF` |
| Primary purple | `#6D28D9` / `#7C3AED` |
| Lavender accent | `#A78BFA` / `#C4B5FD` |
| Muted text | `#B8B2CC` |
| Paper (only if needed) | `#F2EEE5` |

## Typography
- Display: **Anton** (single weight, uppercase titles).
- Text: **Geist** (Regular / Medium / SemiBold / Bold).
- Mono: **Geist Mono** (URLs and labels).

## Files

| Asset | Size | Use |
| --- | --- | --- |
| `banners/github-banner-galaxy.svg` | 1280×320 | GitHub README (animated, EN tagline, already applied) |
| `banners/x-header-1500x500.png` (`.svg` source) | 1500×500 | X/Twitter header (ES tagline) |
| `banners/linkedin-banner-1584x396.png` (`.svg` source) | 1584×396 | LinkedIn banner: Saturn scene, "SOFTWARE DEVELOPER" + yeraytc.dev |
| `avatars/avatar-clean-800.jpg` | 800×800 | LinkedIn avatar (clean square crop) |
| `avatars/ring-conic.png` | 1024×1024 | GitHub & X avatar (conic black/purple ring, transparent corners) |
| `avatars/monogram-yTC.svg` + `-512/-180/-64.png` | 512×512 | Favicon, app icon, fallback avatar |
| `og/og-image-1200x630.png` (`.svg` source) | 1200×630 | Open Graph image for portfolio & shared links |
| `templates/post-linkedin-1200x1200.png` (`.svg` source) | 1200×1200 | LinkedIn post template |
| `templates/post-x-1600x900.png` (`.svg` source) | 1600×900 | X post template |
| `whatsapp/catalog-1..5-*.png` (`.svg` source) | 1080×1080 | WhatsApp Business catalog (5 services) |

Notes:
- WhatsApp Business keeps the personal profile photo as-is.
- The original photo lives in `brand/source/` (gitignored), never published.
- To edit a template: change the text in the `.svg` and re-export with
  `rsvg-convert -w <width> file.svg -o file.png`.
