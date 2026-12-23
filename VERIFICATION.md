# Verification

How we know this skill reproduces Resend's design direction. Made with `design-system-extractor` on 2026-12-23.

## 1. What was captured
- Public pages discovered: 1112 (135 page templates). 69 were sampled; 67 distinct pages were captured at 1440px and 390px (the other two led to pages already captured). Left out as near-duplicates: about 45 framework/integration pages, investor and partner perk pages, staff profiles, most docs.
- Eight key pages were also captured losslessly for pixel inspection.
- Dashboard: none. The skill covers marketing pages only.
- Fonts on the reference: Domaine Display, ABC Favorit, Inter, Commit Mono. Used here: Playfair Display, Familjen Grotesk, Inter, Commit Mono. The two commercial fonts were replaced by the open fonts that two blind judges both ranked first out of six.

## 2. Method
- **Generators:** fresh agents with only the skill and a short brief for a fictional brand.
- **Judges:** separate fresh agents, two per page, shown unlabeled full-page screenshots of a real page and the candidate at the same width. Scores 0 to 100 on Typography, Colour, Layout, Components, Decoration, Gestalt. Weighted = 0.15T + 0.15C + 0.20L + 0.20Comp + 0.10D + 0.20G.
- **Controls each round:** two real pages of the same template (calibration, must be 85 or more), a generic page (negative, must be 60 or less), a real page of another well-designed dark site (must be 75 or less).
- **Pass rule:** raw mean 90 or more, or calibrated 95 or more with raw 85 or more; every page 82 or more; every dimension 80 or more; controls in range.

## 3. Rounds
| round | pages x judges | raw mean | calibrated | lowest page | lowest dimension | calibration | negative | other site | what changed afterwards |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 3 x 2 (home, feature, pricing) | 90.9 | 94.4 | 90.2 | T 87.5 | 96.3 | 5.4 | 41.2 | looser serif, darker tiles, quieter feature backdrop, stronger badges, pricing rhythm, mobile overflow; then, after an example failed originality, new template copy and order and a composition rule |
| 2 | 3 x 2 (home, feature, contact) | 90.0 | 93.1 | 88.5 | T 86.8 | 96.7 | 6.0 | 42.4 | rules for framing invented modules and keeping data grey; two small CSS details |

Both rounds passed on the raw score. Neither reached the calibrated bar of 95. Round 2 passed by 0.02 points (90.02), far less than judge noise, so read the result as "about 90".

## 4. Final round detail
| page | judges | T | C | L | Comp | D | G | weighted |
|---|---|---|---|---|---|---|---|---|
| A homepage | 2 | 88 | 94 | 92 | 91 | 90 | 92 | **91.2** |
| B feature page | 2 | 86 | 94 | 92 | 88 | 90 | 92 | **90.4** |
| C contact page | 2 | 86 | 88 | 88 | 91 | 86 | 90 | **88.5** |
| other site | 2 | 34 | 54 | 42 | 44 | 37 | 42 | **42.4** |
| calibration | 2 | 98 | 98 | 95 | 96 | 96 | 98 | **96.7** |
| negative | 2 | 5 | 3 | 14 | 6 | 2 | 3 | **6.0** |

## 5. Generalisation test
| example | brand / domain / accent | style score | own brand? | leaked reference terms |
|---|---|---|---|---|
| dental-clinic | Alder Row Dental / clinic / `#2fc7b5` | 91.8 | yes | 0 |
| language-app (first build) | Parlo / consumer app / `#ff6f91` | 91.7 | **no** | 0 |
| language-app (rebuilt) | same brief, new agent | 90.1 | yes | 0 |
| river-trust | Wendle River Trust / non-profit / `#8ccf4d` | 90.5 | yes | 0 |

The first language app followed the reference's homepage almost section by section. The skill was changed, not the page, and a new agent rebuilt it from the same brief. The dental clinic and river trust pages were built before that change and were not rebuilt.

## 6. Known gaps
- **Type is the weakest dimension.** Every judge noticed that the open serif is wider and higher in contrast, and the open grotesk narrower and slightly heavier, than the commercial originals.
- 3D objects are less refined than the reference's offline renders: some grain, simpler materials. They need WebGL; without it a plain shaded sphere appears.
- The original has real customer logos, photographs and dense screenshots. Pages without such material look sparser.
- The changes made after round 2 are small but were not judged again.
- The two judges of a page often gave nearly identical scores, so they are less independent than two people would be.
- Originality was checked by one judge per page. Judges still recognised the hero lighting and the cropped footer name as echoes.
