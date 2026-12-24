# Verification

How we know this skill reproduces Resend's design direction. Made with `design-system-extractor` on 2026-12-23.

## 1. What was captured
- Public pages discovered: 1112 (135 page templates). 69 were sampled; 67 distinct pages were captured at 1440px and 390px (the other two led to pages already captured). Left out as near-duplicates: about 45 framework/integration pages, investor and partner perk pages, staff profiles, most docs.
- Eight key pages were also captured losslessly for pixel inspection.
- Dashboard: see section 7.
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

## 6. Known gaps (marketing)
- **Type is the weakest dimension.** Every judge noticed that the open serif is wider and higher in contrast, and the open grotesk narrower and slightly heavier, than the commercial originals.
- 3D objects are less refined than the reference's offline renders: some grain, simpler materials. They need WebGL; without it a plain shaded sphere appears.
- The original has real customer logos, photographs and dense screenshots. Pages without such material look sparser.
- The changes made after round 2 are small but were not judged again.
- The two judges of a page often gave nearly identical scores, so they are less independent than two people would be.
- Originality was checked by one judge per page. Judges still recognised the hero lighting and the cropped footer name as echoes.

## 7. Dashboard mode
Added on 2026-12-24. Marketing files (`studio.css`, `studio.js`, the three marketing templates, their references and examples, `build.py`) are unchanged.

**Captured:** 29 logged-in screens at 1440x900 in dark and in light, 27 screens of an empty account, and 6 open states (dialog, drawer, menus, select) in both themes. All were filled with sample data; none of it is in this repository.
**Not available:** sent items, logs and metrics had no data. Chart series, bars, tooltips and legends are therefore **derived** from the empty chart frame, one sparkline and the marketing windows.
**Fonts:** Inter and Commit Mono are the reference's own. The page title uses Host Grotesk 500 instead of the commercial face, chosen by the author from eleven settings of nine open fonts shown side by side, not by blind judges.

**Method:** as in section 2, with single 1440x900 screens: list against list, record against record, settings against settings. Settings were judged in light, the rest in dark. Calibration: two real settings screens. Other site: a different product's list screen.

| round | pages x judges | raw mean | calibrated | lowest page | lowest dimension | calibration | negative | other site |
|---|---|---|---|---|---|---|---|---|
| 1 | 3 x 2 | 91.4 | 93.3 | 90.8 | D 88.8 | 97.9 | 10.2 | 41.0 |

| page | T | C | L | Comp | D | G | weighted |
|---|---|---|---|---|---|---|---|
| A list, marina, dark | 95 | 92 | 92 | 92 | 88 | 94 | **92.3** |
| B record, language school, dark | 93 | 90 | 90 | 88 | 91 | 92 | **90.8** |
| C settings, cold storage, light | 93 | 88 | 93 | 90 | 87 | 92 | **91.0** |

It passed on the raw score (90 or more), not on the calibrated bar of 95. Only one round was run.

**Example:** `examples/bakery-dashboard` (overview, Oddfellow Rye, `#f0b429`), built by a fresh agent after the round 1 fixes: 89.3 from two judges (target 85). Originality judge: yes. It named the shell and the slash-style footer link as the parts that still feel borrowed.

**Changed after round 1 and not judged in a new round:** calmer rules for custom modules, records and settings; sidebar tool icons; title size. The example was built with these. **Changed after the example:** footer link in plain words, 40px gaps on overviews, slightly looser large figures.

**Known gaps**
- Judges found product-specific modules denser and more colourful than anything in the reference. That is partly the point of the skill and partly a real difference.
- The title face is close, not identical.
- Empty-state objects are drawn live and are simpler than the reference's renders; without WebGL the tile stays empty.
- Empty states, steps, galleries, editors, limits, drawers and the light list were compared by the author only, not by judges.
- The two judges of a page gave nearly the same scores, so they are not fully independent.
