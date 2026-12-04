# Pills2U Brand Guidelines

<p align="center">
  <img src="logos/pills2u-logo.png" alt="Pills2U logo" width="420">
</p>

Every Pills2U page, post, listing, ad and document uses one logo, one palette and one typeface: the ones live on [pills2u.co.uk](https://pills2u.co.uk/). The values below were read from the site's own styles on 3 December 2026, so anything built to them will match the website.

These rules replace older palettes used in some past work (`#1E6F99`, `#4DA8D0`, `#374D6E`, `#269FB0`). Those are not current brand colours.

## Contents

- [What's in this repository](#whats-in-this-repository)
- [Logo](#logo)
- [Colour palette](#colour-palette)
- [Typography](#typography)
- [Buttons, cards and links](#buttons-cards-and-links)
- [Voice and wording](#voice-and-wording)
- [Imagery](#imagery)
- [Open questions](#open-questions)

## What's in this repository

| Path | What it is |
| --- | --- |
| `logos/pills2u-logo.png` | Full wordmark, transparent background, 1554 × 416 px |
| `logos/pills2u-icon.svg` | Cross icon as vector artwork, any size |
| `logos/pills2u-icon-1024.png`, `-512.png`, `-180.png` | Cross icon as PNG, transparent background |
| `tokens/colors.css` | Brand colours and font as CSS variables |
| `tokens/tokens.json` | The same values as JSON, for other tools |

## Logo

Pills2U has two marks: the full wordmark for most uses, and the cross icon where space is small or square.

### Wordmark

<img src="logos/pills2u-logo.png" alt="Pills2U wordmark" width="320">

The word "pills2u" in lowercase, in aqua `#5CE1E6`. To its left sit three line-drawn pills (a capsule, a round tablet and a hexagonal tablet) shaded from dark teal `#127F72` to bright aqua `#1BFFF9`. Always use the lettering and the pills together, and never retype the word in another font.

### Icon

<img src="logos/pills2u-icon.svg" alt="Pills2U icon" width="96">

A solid blue cross (`#17A8D1`) inside an outlined teal cross (`#0AD5D3`). Use it for social profile pictures, the website's browser tab icon, app icons and anywhere the wordmark would be too small to read.

### Which file to use

| File | Use for |
| --- | --- |
| `pills2u-logo.png` | Websites, social posts, documents. Not for print or for enlarging. |
| `pills2u-icon.svg` | Any size, including print |
| `pills2u-icon-1024.png`, `-512.png`, `-180.png` | Social avatars, app icons, browser tab icons |

### Clear space and minimum size

- Keep empty space around the logo at least as wide as the height of the letter "u" on every side.
- Show the wordmark no smaller than 120 px wide on screen or 30 mm in print.
- Show the icon no smaller than 16 px on screen.

### Backgrounds

- Best on white or the light background `#F3F9FB`.
- On navy `#254762` it works, and the aqua stays readable.
- Avoid mid-tone blues and teals, photos with busy detail, and any background close to the aqua.

### Do not

- Stretch, squash, rotate or crop the logo.
- Recolour it, add shadows or outlines, or put it in a box.
- Rearrange the pills or separate them from the lettering.
- Capitalise the wordmark. In running text, write the name as "Pills2U".

## Colour palette

Three colours carry the brand: primary blue for actions, teal for accents, and navy for all text. Most layouts are white or the light background, with blue reserved for buttons and links.

| Swatch | Name | Hex | RGB | Use for |
| --- | --- | --- | --- | --- |
| <img src="assets/swatches/04ABD4.svg" width="24" alt=""> | Primary blue | `#04ABD4` | 4, 171, 212 | Buttons, links, key highlights, borders on focus |
| <img src="assets/swatches/0CD4D4.svg" width="24" alt=""> | Teal | `#0CD4D4` | 12, 212, 212 | Accents, secondary buttons, hover states, badges |
| <img src="assets/swatches/254762.svg" width="24" alt=""> | Navy | `#254762` | 37, 71, 98 | All body text and headings; footer and dark section backgrounds |
| <img src="assets/swatches/F3F9FB.svg" width="24" alt=""> | Light background | `#F3F9FB` | 243, 249, 251 | Section backgrounds, cards, panels |
| <img src="assets/swatches/F9F9FF.svg" width="24" alt=""> | Section tint | `#F9F9FF` | 249, 249, 255 | Alternate section backgrounds |
| <img src="assets/swatches/FFFFFF.svg" width="24" alt=""> | White | `#FFFFFF` | 255, 255, 255 | Page background; text on blue, teal or navy |
| <img src="assets/swatches/7F8DBB.svg" width="24" alt=""> | Muted text | `#7F8DBB` | 127, 141, 187 | Secondary labels, captions, table detail |
| <img src="assets/swatches/BDC5DE.svg" width="24" alt=""> | Pale text | `#BDC5DE` | 189, 197, 222 | Placeholders, disabled text |
| <img src="assets/swatches/53CEB8.svg" width="24" alt=""> | Accent green | `#53CEB8` | 83, 206, 184 | Success messages, in-stock labels |
| <img src="assets/swatches/FF9A61.svg" width="24" alt=""> | Accent orange | `#FF9A61` | 255, 154, 97 | Offers and attention notes, used sparingly |
| <img src="assets/swatches/FD95D6.svg" width="24" alt=""> | Accent pink | `#FD95D6` | 253, 149, 214 | Warnings and "remove" actions |

**Logo colours** (inside the logo only, never retyped elsewhere): aqua `#5CE1E6`, icon teal `#0AD5D3`, icon blue `#17A8D1`.

### Pairing rules

- Text is navy `#254762` on white or light backgrounds, and white on navy.
- Button text is white on primary blue `#04ABD4`. Use bold or semibold weight, as white on this blue is lighter than ideal for small text.
- Never put teal or blue text on navy, or teal text on white, for body copy: the contrast is too low to read comfortably.

## Typography

The brand typeface is **Nunito**, a free rounded sans-serif from [Google Fonts](https://fonts.google.com/specimen/Nunito). Use it for everything: web, social, print and documents. Where Nunito isn't available, fall back to Arial.

| Element | Weight | Size (web) |
| --- | --- | --- |
| Page title (H1) | Bold 700 | 32 px |
| Section heading (H2) | Regular 400 | 24 px |
| Body text | Regular 400 | 16 px |
| Navigation | Regular 400 | 16 px |
| Footer text | Regular 400 | 15 px |
| Buttons | Semibold 600 | 13 px |
| Logo-style display text (ads, banners) | Extra bold 800 or Black 900 | As needed |

Set text in sentence case. Keep body text navy `#254762` at a line height of about 1.5.

## Buttons, cards and links

Shapes are soft and rounded, matching the Nunito letterforms and the logo's pills.

- **Primary button:** primary blue `#04ABD4` fill, white semibold text, fully rounded (pill) ends. On hover, darken slightly or switch to teal `#0CD4D4`.
- **Secondary button:** white fill, primary blue border and text, pill ends.
- **Cards and panels:** white or `#F3F9FB`, rounded corners of 16–24 px, a thin light border or a very soft shadow.
- **Links:** primary blue `#04ABD4`; underline on hover.
- **Badges and labels:** small pill shapes; green `#53CEB8` for in stock or success, pink `#FD95D6` for out of stock or warnings.
- **Footer:** navy `#254762` background with white text and the logo on a light panel or the icon alone.

## Voice and wording

Pills2U sounds like a trusted, registered UK pharmacy: clear, calm and caring, never pushy or sensational.

- Write plainly, in short sentences and UK English.
- Lead with safety and trust: GPhC registration (9013275), clinical review and discreet delivery.
- Refer to the people who review consultations as "our prescribers" or "our clinical team", not "pharmacists".

### Compliance rules for prescription weight-loss medicines

These follow ASA and MHRA rules, which ban advertising prescription-only medicines to the public.

- On service pages, ads and social posts, never name a prescription medicine or use "jab", "pen", "injection" or "GLP-1". Describe a consultation and prescribing service instead.
- Any price comparison uses prices read from each provider's own website, with the date checked, and compares standard single-order prices unless agreed otherwise. It shows where a competitor is cheaper, and the superintendent pharmacist signs it off before it goes live.
- When a review was rewarded, say so beside it. Never offer points or rewards for Trustpilot reviews.

## Imagery

Images show people, healthy routines and the service, never the medicine itself.

- Use bright, natural photography of real-looking people, or simple flat illustrations in the brand colours.
- Line icons should match the logo's pill drawings: rounded line ends and teal-to-aqua tones.
- Never show injection pens, needles, vials or branded medicine packs.
- Avoid before-and-after body images and anything that promises a specific weight loss.

## Open questions

- [ ] Get the original logo artwork (AI, EPS, SVG or PDF) from the designer, for print and signage.
- [ ] Confirm the typeface used in the wordmark lettering.
- [ ] Update older website pages, and the WordPress content skill, that use the retired palette.

---

© Pills2U Ltd. All rights reserved. The Pills2U name and logos are not licensed for use by others.
