# Logos, photos and accreditation logos

Each site keeps its own images in its repository's `src/images/`. The component previews here use copies of the Coastline images, in `assets/coastline/`, so this folder works on its own.

Never redraw, recolour or stretch a logo.

## Logos

| Site | Header logo | Notes |
| --- | --- | --- |
| Coastline Safety Services | `hargreaves-coastline/src/images/logo.webp` (2000 × 500) | The charcoal (#494f58) "C" with three teal waves, and the COASTLINE / SAFETY SERVICES wordmark, on near-white (#fefefe). 56px tall in the header, 44px on phones. |
| SES Utilities | `hargreaves-ses/src/images/ses-logo.webp` | The red "SES UTILITIES" crosshair logo. 64px tall, 44px on phones. |
| Derbyshire Fire & Safety | `hargreaves-derbyshire/src/images/dfs-logo.webp` (550 × 128) | The crest beside "DERBYSHIRE" (black) and "FIRE & SAFETY" (crimson), on near-white. 64px tall, 44px on phones. |
| Hargreaves Utility Group | `hargreaves-group/src/images/hug-header-logo.webp` | The fire, lightning and water emblem with the HARGREAVES / UTILITY GROUP wordmark, for the black header. The full logo with the three company logos is `hug-logo-full.webp`, shown in the hero. |

- **Favicons:** each site ships `favicon.ico` (16/32/48), `icon-192.png`, `icon-512.png` and a 180px `apple-touch-icon.png` in its `src/`. Coastline's is its emblem on a white rounded tile; Derbyshire's is the crest.
- **Group emblem in the company footers:** `src/images/hargreaves-utility-group.webp`, 128 × 128 on black, shown at 44px with 8px corners beside "A Hargreaves Utility Group company", linking to hargreavesutilitygroup.co.uk.
- **Company logos on the group site:** the group's Our Companies cards and hero use copies of the three company logos. When a company's logo changes, update the group site too.

## Accreditations

Scheme logos shown in the company footers on white tiles, 52px tall (40px on phones, all on one row): CSCS, EUSR, IHEEM and SafeContractor, in each company site's `src/images/accreditations/`. They are small source files (about 100px wide), so they look slightly soft; sharper copies come from each scheme's member area.

Show a scheme's logo only where that company holds the accreditation. The group site shows none.

## Photos

Real work photos, stored at about twice their display size, each with alt text that says what it shows. The Coastline photos used by the previews:

- `van.jpg`: the blue Coastline van on a beach. Home page hero.
- `thermal-camera-lighthouse.jpg`: a handheld thermal camera showing a lighthouse's heat image, on a coastal cliff. Thermal Imaging page.
- `lightning-site-1.jpg`, `lightning-site-2.jpg`: engineers testing down conductors on stone walls with clamp meters, a lighthouse behind. Lightning Conductor Testing page, shown 250px tall in a PhotoRow.

SES and Derbyshire use their own vehicle and site photos; see each site's README.
