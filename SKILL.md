---
name: resend-design
description: A design direction for landing pages and product dashboards, modeled on Resend and adapted to ANY brand. Marketing mode is a dark "photo studio": pure black pages, high-contrast serif titles, grotesk headlines that fade from white to grey, one rendered 3D object, glass buttons, hairline frames that dissolve, and one accent used only as light. Dashboard mode is a quiet flat console, dark or light: hairline sidebar, pill tabs, airy tables, outlined cards, one white (or black) main button, tinted status badges, charts in one accent. Use when building a landing page, homepage, product, pricing, contact or signup page, or a dashboard, admin, record, settings or onboarding screen, and no other design system is specified, when the user wants a "Resend-like" or premium black look, or when this skill is named. It produces the user's own brand and content in this style, never a copy of Resend.
---

# Studio design direction (modeled on Resend)

This skill borrows **how the reference designs**: structure, rhythm, type, light and restraint. It does not borrow what it says. The result is always the user's brand, product, words and accent. A visitor should think "this is beautifully made", never "this is Resend".

The idea in one line: **a black photo studio**. The page is unlit. Type, a few hairlines and one object catch the light.

## Step 0: mode
| The user wants | Use |
|---|---|
| A page that sells or explains | This file, `assets/studio.css`, `assets/studio.js`, a template from `assets/`, `references/sections.md`, `references/design-rules.md`, `references/objects.md` |
| A logged-in screen: dashboard, list, record, settings, billing, onboarding, editor, internal tool | **Dashboard mode**: go to the section below. `references/dashboard.md`, `assets/dash.css`, `assets/dash.js`, `assets/template-dashboard.html` (list or overview), `assets/template-detail.html` (one record), `assets/template-settings.html` |
| Both | Separate files. Never load `studio.css` and `dash.css` on the same page. |

Records of the user's own data, or a signed-in state, mean Dashboard. Words addressed to a future customer mean Marketing.

## Dashboard mode
Read `references/dashboard.md` in full, then:
1. **Compose first.** Name the product's five nouns, the one question this screen answers, and one module that exists only for this product. The sidebar, columns, facts, tabs and settings come from those, never from the template's or the reference's list. A console with the reference's menu and new nouns is a copy, and fails.
2. Copy the closest template, set `--accent` in the BRAND block and `data-theme` (`dark` by default, `light` on request or for bright workplaces). Leave the PASTE markers alone. Rewrite every word, menu and dialog.
3. Build overviews, empty states, steps, galleries, limits and editors from the snippets in `references/dashboard.md`. Page-specific CSS uses the `--` variables only.
4. Run `scripts/build.py`, then screenshot at 1440x900 and 390px, open one menu and one dialog, and check:
   - [ ] One main button; it is white (black in light). The accent appears only in the workspace tile, data and switches.
   - [ ] 14px Inter; one title in the title face; no serif, no subtitle under a list title.
   - [ ] Facts and stats without boxes; cards outlined, never filled or nested; one badge column at most.
   - [ ] Believable data in every row, varied where real data varies; 10 or more rows on a list.
   - [ ] Nothing left of the template's words (Kilnhouse, firings, glazes, shelves, `/handbook`).
   - [ ] No sideways scroll on a phone; name, status and actions stay visible.

**Everything from here on is Marketing mode.**

## Step 1: brand brief (write it down before building)
- **Brand:** name, logo (theirs, or a simple solid mark + wordmark), and **one accent** set in the BRAND block (`--accent`). Pick a saturated, mid-to-light colour: it has to glow on black. Dark brand colours: use a lighter relative for `--accent`.
- **Product and domain:** what it does and for whom. What does its real screen, menu, plan, map or document look like? You will draw it.
- **Object:** which 3D form suits it (`references/objects.md`). Different brands must get different forms.
- **Voice:** titles of 2 to 5 words, often on two lines. Subtext of two short sentences, 15 to 25 words. Verbs and facts, no hype, no exclamation marks. Buttons of 2 or 3 words.
- **Architecture:** real nav items (4 to 7), plans, footer groups.

## Step 2: build
1. Copy the closest template to your output file: `assets/template-home.html` (homepage), `assets/template-feature.html` (product or feature page), `assets/template-pricing.html` (pricing). For contact/enterprise, launch and index pages start from the closest one and use snippets in `references/sections.md`.
2. Set the BRAND block. Leave the PASTE markers alone and do not edit the pasted CSS. Page-specific CSS goes in the BRAND `<style>`.
3. Keep, drop, reorder or add sections by their ROLE comment. **Keep the page long**: a homepage has 10 to 14 sections, a feature page 8 or 9, pricing 9 to 11.
4. **Rewrite every word**, including UI text inside windows, alt text and the giant footer name.
5. Redraw the inside of every window for this product. An app has screens; a clinic has a booking view and a treatment plan; a cafe has a menu and an order; a school has a timetable. Never leave code in a window unless the product is for developers.
6. Run `python3 <skill-dir>/scripts/build.py page.html`, then screenshot at 1440 and 390 and go through the checklist.

## Compose your own page (do this before writing copy)
The style is shared; the story must be the brand's. A page that walks through the reference's homepage section by section with new nouns is a copy, and fails.
1. Write the five questions this audience asks, in the order they ask them. Each answer is a section. **That list sets the order**, not the template.
2. **Invent at least three modules that exist only for this product**, drawn in the same materials (hairline, black, small type, one light): a map, a timetable, a before and after, a route, a score, a menu, a growth chart, a floor plan.
3. From these five template modules use **at most three** on one page: picker + window, linked windows, document window, three-pane window, tab cards + app window. Developer products may use four.
4. Move things: put the bare list or the quote early, prices in the middle, or open with the module that matters most right after the hero.
5. Code-style panels (`.code`) only for developer products. Others use rows, cards, timelines and conversations.
6. No headline may keep the rhythm of a template headline ("X, step by step", "Fix it once. Fix it properly."). Status pill in the footer only for a service that has a status.

## Page recipes (by role)
These are starting points for section types, not a sequence to retrace.
- **Homepage (software):** split hero with object → proof panel → tile head + picker + large window → two show cards → linked windows → tile head + document window → two show cards → tile head + full-width three-part window → bare 3x3 list → one quote → tile head + tab cards + app window → strip of quotes → serif close + ghost name → footer
- **Feature page:** centred hero with tile → full window with accent line → text beside window → three charcoal cards → second full window → one quote → tab cards + window → price callout → mark close → footer
- **Product page with more drama:** "rise" hero (window emerging from accent light) → the same middle as a feature page
- **Pricing:** serif title → switch and scale → plan columns → extra boxes → grouped comparison tables → names → questions → strip of quotes → mark close → footer
- **Contact / enterprise / waitlist:** lead-gen hero (title and three facts beside a form) → big figures → chart → seals → dotted 3-column figures → story cards → three charcoal cards or more → questions → close with the form again → footer
- **Local business, event, non-profit:** split hero with object → proof (press, awards, memberships) → tile head + picker of services + window showing the menu/plan/timetable → two show cards → bare 3x3 list → quote → prices as plan columns or a hairline grid → questions → serif close → footer

## What never changes
- Pure `#000` page. No section backgrounds, no light sections, no grey bands.
- 1280px frame with 24px gutters (1232px content). Narrow content is 1024px or 960px.
- Serif for the page title and at most one closing statement; grotesk `.h2` for sections; Inter for everything else.
- The white-to-half-white diagonal fade on every title, headline and large figure.
- Buttons are dark glass with 16px corners. There is no solid coloured button, and the white fill appears only on hover.
- Frames are 1px hairlines that dissolve downward. Light sits on top edges.
- 96px above and below sections, about 190px between content of neighbouring sections. Emptiness is deliberate.
- The accent is light: an edge, a glow, one phrase, one active icon, one tag.

## What changes per brand
Accent, name and mark, every word, the 3D form and tile forms, the picker items, all window contents, icons, plans, section order and count.

## Imagery
- **Studio object** (hero, tiles): a rendered dark thing, almost lost in shadow. Use one large object per page and 1 to 4 tiles. Give tiles different hues with `--art-2`, `--art-3`, `--art-4` (relatives of the accent).
- **Windows:** the most important visual. Real data, real density, small type (12 to 14px), status tags. At least three on a homepage.
- **Photographs:** only the user's own. Black and white or dark, inside a window or a 24px-radius frame, never full-bleed behind text. Never invent stock photo URLs. Avatars use `.ava`.
- **Icons:** line, 1.6 stroke, via `<i data-i="name">`. The available names are listed in `references/sections.md`.

## Restraint
- No coloured or gradient section backgrounds, no purple-blue gradients, no drop shadows, no glow around cards, no coloured buttons.
- No bold headings (weight 400), no uppercase headings, no pill badge above the hero title, no emoji.
- No highlighted "most popular" plan. All plan buttons look the same.
- One accent phrase, on a homepage only. On every other page all headlines fade from white to grey.
- Questions (`.faq`) belong on pricing and contact pages. On homepages and feature pages leave them out unless asked: eight filled rows weigh the page down.
- Pricing pages stay almost monochrome: no tiles, no accent headline, no product showcase.
- Keep flow windows airy: 256px nodes, two branches, three rail icons, and one short accent segment on a wire.
- Do not box everything: the 3x3 list and quotes have no cards.
- Do not fill the empty space between sections, and do not shrink it.
- **Don't clone the reference:** no cube of small cubes, no email or developer theme unless the product needs it, no Resend slogans, names or customers.

## Rules that break the look when missed
- **Modules you invent** (charts, maps, timelines, grids) sit inside a `.win` with a `.bar` header, not loose on the page. Draw their data in white and greys; the accent marks only the latest or active item. Never a wide band of saturated colour.
- **Quotes:** name plus a grey role line; four or more go in the edge-cropped `.strip`.
- **Hero h1:** `.d1` 96px/1 on the homepage only; `.d2` 76.8px/1 on other pages. Two lines at most on desktop.
- **Section h2:** 56px, tracking -.05em; 1.2 line height on homepages and 1.0 (`.tight`) on feature pages. Two short lines are better than one long one.
- **Lead:** 18/27, `#a1a4a5`. Card text 14/22, same colour. Pure white only for button labels, names and key UI text.
- **Heads:** centred when a tile or eyebrow sits above; left-aligned above two-column cards and the 3x3 list. Mix both on a page.
- **Header:** 58px, transparent, no border; it blurs only after scrolling.
- **No customers yet?** Keep the shape of the proof sections and fill them honestly: awards, memberships, press, places served, or one founder's note in the quote layout.
- **Actions:** one glass button plus one quiet text action. Never two glass buttons side by side.
- **Status colours** (`--ok`, `--info`, `--warn`, `--bad`, `--note`) only inside product UI and tick lists.

## Checklist
- [ ] Brief written; one accent in the BRAND block; built with `scripts/build.py`.
- [ ] No leftover template words ("Marlow", buildings, repairs) unless true for this brand.
- [ ] Section order comes from this audience's questions; at least three modules are unique to this product; at most three of the five template modules are used.
- [ ] A 3D form chosen for this product, not the template's default by habit.
- [ ] Every window shows this product, filled with believable data and no empty panes.
- [ ] Page is black from top to bottom; accent appears only as light.
- [ ] Serif appears in the title and at most one more place; headlines are weight 400 and fade.
- [ ] Buttons are glass; one per group.
- [ ] Section count matches the recipe; spacing untouched.
- [ ] No invented real-world companies, awards or statistics presented as fact when the user gave real data.
- [ ] 1440px and 390px screenshots checked: no sideways scroll, no clipped text, objects rendered.
