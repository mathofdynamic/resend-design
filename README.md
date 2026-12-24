# resend-design

A design-direction skill for AI coding agents (Claude Code and others that read `SKILL.md`). It makes landing pages and product dashboards in a style modeled on **Resend** for **any brand and product**. Landing pages: pure black pages, a large high-contrast serif title beside a rendered dark 3D object, tight grotesk headlines that fade from white to grey, glass buttons, hairline frames that dissolve, and one accent used only as light. Dashboards: a quiet flat console, dark or light, with hairlines, airy tables and one main button. It does not copy Resend's content or brand.

## Examples
Built by fresh agents that had only this skill and a one-paragraph brief, for three unrelated, invented brands:

| Dental clinic | Language app | River trust (non-profit) |
|---|---|---|
| ![Dental clinic](examples/dental-clinic.jpg) | ![Language app](examples/language-app.jpg) | ![River trust](examples/river-trust.jpg) |

And one logged-in screen, for an invented bakery group:

![Bakery dashboard](examples/bakery-dashboard.jpg)

The HTML of each example is in [`examples/`](examples/). All names, quotes and figures in them are fictional.

## How well does it match?
Blind visual judges compared pages built with this skill against Resend's real pages, ignoring brand and wording.
Final round: **90.0 / 100 raw, 93.1 calibrated** (Resend's own pages score 96.7 against each other). The pass mark was 90 raw, so this is a narrow pass, within judge noise of about 3 points. Dashboard screens, judged separately: **91.4 raw, 93.3 calibrated** in one round. Method, controls, every round and known gaps: [VERIFICATION.md](VERIFICATION.md).

## Install
```bash
git clone https://github.com/mathofdynamic/resend-design ~/.claude/skills/resend-design
```
Then ask for a page or a dashboard, for example: "Build a landing page for a dental clinic called Brightsmile, teal accent, using resend-design."

## What adapts and what stays
| Changes per brand | Stays (the direction) |
|---|---|
| Accent colour and its related hues | Pure black page; colour only as light |
| Name, mark, every word | Serif title, grotesk headlines, Inter text, white-to-grey fade |
| The 3D object (10 built in, or write your own) | One dark studio object, lit from the upper right |
| What the product windows show, and modules invented for the product | Hairline frames, light on the top edge, content that melts away |
| Section choice and order | 1232px frame, 96px section padding, generous emptiness |

## Contents
- `SKILL.md`: workflow, composition rule, page recipes, rules, checklist
- `assets/`: marketing: `studio.css`, `studio.js` (icons, tabs and the WebGL object renderer), templates for homepage, feature and pricing pages; dashboard: `dash.css`, `dash.js` (icons, menus, dialogs, tables, charts, empty-state objects), templates for a list, a record and settings
- `references/`: measured design rules, section patterns, 3D objects, dashboard rules and snippets
- `scripts/build.py`: inlines the assets into a page

The two modes have separate stylesheets and are never mixed.

## Disclaimer
Not affiliated with or endorsed by Resend. This skill describes a visual direction in original code; it contains no Resend logos, copy, images or proprietary fonts. Fonts load from Google Fonts and jsDelivr. Use it to make your own brand look great, not to imitate Resend.

License: MIT.
