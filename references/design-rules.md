# Measured design rules

Measured on 67 public pages at 1440px and 390px from computed styles, then checked against magnified pixels. "The accent" means the brand's accent. The CSS already contains these values; use this file to judge or extend.

## 1. Essence
1. An unlit black page where type and edges catch light.
2. A high-contrast serif title beside a rendered dark object.
3. Tight, light-weight grotesk headlines that fade from white to grey.
4. Frames made of hairlines that disappear downward, with a short line of light on the top edge.
5. Product windows with real density, surrounded by a lot of nothing.

## 2. Tokens
| Token | Value |
|---|---|
| Page | `#000` |
| Raised gradient | `#111` to `rgba(0,0,0,.5)` |
| Field, question row, table head | `#111214` to `#18191c` |
| Text | `#f0f0f0`; secondary `#a1a4a5`; muted `#6f7476` |
| Hairline | `rgba(214,235,253,.19)` for panels, plans, tables; `rgba(217,237,254,.145)` for cards and windows |
| Fade | `linear-gradient(to bottom right, #fff 30%, rgba(255,255,255,.5))` clipped to text |
| Radii | 24 cards and windows, 16 buttons, tab cards, plans, 12 inputs and nodes, 8 icon squares, 6 tags |
| Shadows | none on cards; 0 1px 3px 10% black under buttons |
| Frame | 1280 max, 24 gutter; 1024 and 960 inner widths |

## 3. Type
| Role | Size / line | Weight | Tracking | Family |
|---|---|---|---|---|
| Homepage title `.d1` | 96 / 96 | 400 look | -.01em look | serif |
| Page title, serif close `.d2` | 76.8 / 76.8 | same | same | serif |
| Section `.h2` | 56 / 67 (home), 56 / 56 (feature) | 400 | -.05em look | grotesk |
| Pricing group `.h3` | 36 / 47 | 400 | -.05em look | grotesk |
| Card title `.h4` | 20 / 26 | 400 | 0 | grotesk |
| Tab card, plan name `.h5` | 16 / 24 | 400 | -.05em | grotesk |
| Lead | 18 / 27 | 400 | 0 | Inter |
| Card text | 14 / 22.4 | 400 | 0 | Inter |
| Quote | 24 / 36 | 500 | 0 | Inter |
| Button | 16 / 24, small 14 / 20 | 600 | 0 | Inter |
| Nav | 14 / 20 | 500 | 0 | Inter |
| Code, data | 14 / 20 | 400 | 0 | Commit Mono |
| Figure | 64, price 36 | 400 | -.01 to -.025em | Inter |
The reference's serif and grotesk are commercial fonts and are not included. The open substitutes need different weight, size and tracking to give the same colour on the page; those corrections live in `--serif-w`, `--serif-ls` and the heading classes. Leave them.
Sentence case everywhere. Uppercase only for 11px captions inside product UI.

## 4. Layout
- Sections have 96px padding top and bottom, so neighbours sit about 190px apart. Feature pages add another 10vh between chapters.
- Two columns: 600 + 32 + 600. Three columns: 389 with 32 gaps. Text beside window: 616 + 96 + 520.
- Homepage hero: 900px high including the header, text inset 64px from the frame, object about 450px wide and vertically centred.
- Centred heads sit 64px above their content. Lead text is balanced and at most about 670px wide.

## 5. Components
- **Button:** 48px (40px small), 16px radius, 2px border of white at 5%, gradient `104deg, rgba(253,253,253,.05) 5%, rgba(240,240,228,.1)`, fine noise, 25px blur behind. In pixels: `#0f0f0f` on the left to a warm `#1b1b1a` on the right. Hover turns it white with black text in 200ms. The small chevron is `#70757e`.
- **Quiet action:** same size, no surface, `#a1a4a5`.
- **Glow panel:** top hairline with 24px rounded corners that vanish within 24px; a 300px line of light in the middle; under it a half-circle of light 400 x 100 starting at `#131313`.
- **Show card:** border on three sides, gone by half height; a 150px sheen on the top edge; 324px scene, then icon, title, text, link with a 40px indent.
- **Charcoal card:** `#111` to black, 24px radius, 32px padding, 40px icon square with light in its top right corner.
- **Tile:** 146px (130 in feature heroes), about 36px radius, dark noisy surface, white light on the top right edge, coloured light on the bottom edge and floor.
- **Large window:** 1232 wide, 990 high, 2px top border, 600px accent line with a white blur on the top edge, content fading out from 60%.
- **Table:** head 36px high with rounded ends, rows 44px, hairlines, dotted underline on terms, green outlined ticks.
- **Question row:** `#141517`, 16px radius, 56px high, 16px gap, chevron on the left.
- **Form:** 16px radius frame, 32px fields with 12px radius, labels 14px grey.
- **Footer:** 144px padding, 300px left column, five columns, 40px row step.

## 6. Light
Key light from the upper right. Two faint warm streaks fall to the right behind the homepage hero, around 5 to 8% brightness. Feature heroes have a barely visible 59px grid. If the background can be clearly described at first glance, it is too bright.

## 7. Colour discipline
The site is about 97% black, white and grey. Hue comes from product UI, one accent phrase, tile floors and window edges. Each chapter may use a different relative of the accent.

## 8. Motion
Hover 150 to 200ms, `cubic-bezier(.4,0,.2,1)`. One gentle rise in the hero. The object drifts slowly. No scroll-jacking, no bouncing.

## 9. At 390px
Header 76px with a menu icon. Object above the title, 64px serif title, everything centred, full-width primary button, 48px section headline, 16px lead. Grids become one column; pickers, tabs and tables scroll sideways inside their own box.
