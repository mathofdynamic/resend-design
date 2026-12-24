# Dashboard mode: consoles, admin, records, settings

For any logged-in product. Measured from 29 screens of the reference product at 1440px, in dark and light. "The reference's colour" always means the brand accent. Parts marked **derived** had no populated reference screen and are built from its empty frames and marketing windows.

Files: `assets/dash.css`, `assets/dash.js`, and `assets/template-dashboard.html` (list or overview), `assets/template-detail.html` (one record), `assets/template-settings.html` (settings). Build with `scripts/build.py`. **Never load `studio.css` or `studio.js` here**: no serif, no fading headlines, no glass buttons.

The idea in one line: **a quiet black room for work**. Text and hairlines on one flat surface, one white button, colour only where it carries meaning.

## 1. Compose this product first
The look is constant; the screens are not. Before opening a template write down:
1. **The five nouns** its users say all day (patients, visits, invoices; plots, harvests, sensors). They become the sidebar, in this team's order, grouped by how the work splits: 5 to 11 items, 1 to 4 groups. Do not copy the template's or the reference's groups.
2. **The one question** each screen answers. It picks the pattern:

| The question | Pattern |
|---|---|
| Which records need me? | table, or a gallery if they are recognised by sight |
| How are we doing? | figures + one large chart, then two small charts |
| What is this one thing? | identity, facts, then **the module only this record has** |
| What is happening when? | a schedule, board or map drawn in a `.d-card` |
| How should it behave? | settings cards, or limit rows |
| How do I set it up? | steps |
| Let me make it | full-screen editor |

3. **One module that exists only for this product**, on overview and detail screens: a curve, a floor plan, a route, a dose table, a seating chart. Build it from the same materials: `.d-card`, 1px `--line` hairlines, `--row` inner rules, 12 to 14px text, white and greys, the accent on the live or selected part only: a thin line, a small mark or a dark tint (`color-mix(in srgb,var(--accent) 22%,var(--bg))` with accent text), never rows of solid accent blocks. One marker per state: do not combine a ring, an outline and a fill. Line its inner columns up with the page's four columns, keep text at 12px or more, and leave most of the card empty.
4. The footer strip's two small actions and the sidebar's three tools: what does this team reach for? Drop what does not exist. Write the footer link in plain words, without a leading slash.

## 2. Tokens
| | dark (default) | light (`data-theme="light"`) |
|---|---|---|
| page / footer strip | `#000` / `#141517` | `#fdfdfd` / `#fff` |
| fill: active item, input, table head, quiet button | `#151619` | `#e9e9e9` |
| hover fill | `#1d2225` | `#dadada` |
| edge of controls / card line / row line | `#2b2f34` / `#212629` / `#191b1e` | `#c6c6c6` / `#d7d7d7` / `#eee` |
| text / muted / placeholder | `#f0f0f0` / `#a1a4a5` / `#52595b` | `#191919` / `#4d4d4d` / `#969696` |
| main button | white, black label | black, white label |

- **Accent:** set `--accent` only. It colours the workspace tile, chart series 1, sparklines, rings, meters and switches (`--data`, darkened in light). It never colours buttons, links, the active nav item or headings.
- **Status** (`ok info warn bad note`): badges, dots, destructive actions. Fixed colours, not the accent.
- **Both themes** come free: use the variables, never hex values. Pick dark unless the user or the setting (daylight, clinics, print-heavy work) asks for light. `data-remember` on `<html>` keeps the visitor's choice.

## 3. Type
Inter for everything; Host Grotesk 500 only for the page title; Commit Mono for ids, code and the footer link.

| Role | Size/line | Weight |
|---|---|---|
| Page title `h1` | 28.5/34, -.4px | 500, title face |
| Section on a detail page | 20/28 | 500 |
| Step, limit group, empty title | 20/28 | 600 to 700 |
| Card title | 16/24 | 600 |
| Everything else: nav, tables, fields, body | 14/20 | 400; tabs, workspace 600; quiet buttons 500 |
| Table head | 12/16 | 600, sentence case |
| Fact and stat labels `dt` | 12/16 | 400, CAPITALS |
| Large figure | 35/42, -.4px | 400 |
| Badge, hint, pager | 12/16 | 500 / 400 / 400 |

## 4. Measurements
- **Shell:** sidebar 250px with a right hairline; the workspace ends 40px above the bottom with 16px rounded lower corners, over the footer strip. No top bar, no breadcrumbs on normal screens.
- **Sidebar:** workspace row 40px (24px gradient tile, name, chevron), items 32px with 12px radius and 8px gaps, 18px icons. Groups split by a rule with 24px either side, no group headings. Three small tools at the bottom.
- **Content:** 43px side padding, title centred 50px from the top, first row of controls at 98px. Content runs full width up to 1240px; steps and onboarding use `.d-wrap.narrow`.
- **Controls:** 32px high, 12px radius, 8px gaps. One control height everywhere.
- **Table:** 32px rounded head bar, separate from the rows; rows 57px with a hairline; no outer frame, no zebra, no vertical lines. 13px between toolbar and head.
- **Cards:** 24px radius, 1px line, page-coloured, 16px padding, 24px apart (40px on overviews), 56px footer strip with its button at the left. Never nested, never filled, never shadowed.
- **Shadows:** menus and toasts only.

## 5. Rules that make it look right
- **One white (black in light) button per screen.** It names the act: "Add member". Everything else is a quiet `.d-btn` or an icon button. Card footers hold quiet buttons only.
- Title alone, or title with the buttons on its line. **No subtitle under a list title**, no icon beside it, no date greeting.
- Tabs switch views of the same thing. Active = filled pill. Never underlined.
- The name column is a dashed-underline link (`.d-link`) after a 24px `.d-ava` (people) or 32px `.d-tile` (things). Plain values stay `--text`; an empty value is a dim "-".
- At most **one badge column**. Badges are flat tinted labels, sentence case, one or two words; a count goes in `<b>`.
- Numbers and times are right-aligned; times are relative ("9min ago") on lists.
- Facts and stats have **no boxes**: capitals label, plain value, wide air. Do not turn them into tiles. On a list the strip stays one line high (about 60px): label, value, at most one 35px graphic. A module that needs more height belongs on an overview or a detail page, or behind a tab.
- **Figures larger than the title** (35px) appear on overviews only. On a record use label and value.
- **Records and settings are calm:** two quiet icon buttons beside a record's name; a white button only when the record waits for a decision. A settings title stands alone, the first card follows the tabs directly, with no facts strip between. Rows are one line where they can be: label left, grey values right, more menu last.
- Tables show 4 to 6 columns. Leave out what the record page can say; keep the wide gap in the middle.
- Emptiness is fine. Do not fill the lower half of a detail page with invented panels, and do not add a right rail unless a live preview belongs there (`.d-split`).
- Icons only from `dash.js`, line, no emoji, no coloured icon chips.
- Banned: coloured buttons, gradient cards, glow on cards, KPI tiles with coloured icons, donut charts, avatars with random colours, uppercase buttons, badge rows, marketing copy.

## 6. Snippets
Every name below is a placeholder.

**Header without tabs**
```html
<header class="d-head"><h1>Plots</h1><span class="grow"></span><button class="d-btn primary"><i data-i="plus"></i>Add plot</button><button class="d-btn icon" aria-label="Import"><i data-i="upload"></i></button></header>
```

**Row of a thing** (32px tile instead of an avatar), selection and sorting. `data-table` on the table, `data-filter` on the search input, `data-bulk` on the bar:
```html
<table class="d-table" data-table><thead><tr><th style="width:44px"><input class="d-check" type="checkbox" aria-label="Select all"></th><th><button>Name<i data-i="chevrons"></i></button></th><th class="opt">Crop</th><th>Status</th><th class="r opt"><button>Area<i data-i="chevrons"></i></button></th><th class="act"></th></tr></thead>
<tbody><tr><td><input class="d-check" type="checkbox" aria-label="Select North field"></td><td><div class="who"><span class="d-tile"><i data-i="leaf"></i></span><a class="d-link" href="#">North field</a></div></td><td class="opt">Barley</td><td><span class="d-badge ok">Growing</span></td><td class="r opt" data-v="12.4">12.4 ha</td><td class="act"><button class="d-more" aria-label="Actions"><i data-i="more"></i></button></td></tr>
<tr><td><input class="d-check" type="checkbox" aria-label="Select Creek strip"></td><td><div class="who"><span class="d-tile"><i data-i="drop"></i></span><a class="d-link" href="#">Creek strip</a></div></td><td class="opt">Clover</td><td><span class="d-badge">Resting</span></td><td class="r opt" data-v="3.1">3.1 ha</td><td class="act"><button class="d-more" aria-label="Actions"><i data-i="more"></i></button></td></tr></tbody></table>
<div class="d-bulk" data-bulk hidden><span><span data-count>0</span> selected</span><button class="d-btn">Assign</button><button class="d-btn danger">Remove</button></div>
```

**Loading rows:** `<tr><td><span class="d-skel" style="width:160px"></span></td><td><span class="d-skel" style="width:72px"></span></td></tr>`. A button that is working gets class `busy`.

**Overview figures and charts** (chart data **derived**, frame measured: axis on the right, dashed grid). One large card, then two small ones with `lit`. Series 1 is the accent, others grey; for outcomes set `data-colors="var(--ok),var(--warn),var(--bad)"`. Types: `area`, `line`, `bars` (stacked).
```html
<section class="d-card metric"><div class="d-figs"><dl><dt class="d-cap">Water used</dt><dd>4,120</dd></dl><dl><dt class="d-cap">On schedule</dt><dd>96%</dd></dl><div class="end"><button class="d-btn">All plots <i data-i="chevron-down"></i></button></div></div>
<div class="d-chart" data-type="area" data-h="270" data-names="This week,Last week" data-series="[[420,510,480,640,590,720,760],[400,430,470,500,560,580,610]]" data-labels="Mon,Tue,Wed,Thu,Fri,Sat,Sun"></div></section>
<div class="d-two"><section class="d-card lit"><span class="d-cap">Pump load</span><div class="d-fig">71%</div><div class="d-chart" data-type="line" data-h="180" data-unit="%" data-names="Load" data-series="[[40,52,61,58,71]]" data-labels="06:00,09:00,12:00,15:00,18:00"></div></section>
<section class="d-card lit"><span class="d-cap">Alerts</span><div class="d-fig">9</div><div class="d-chart" data-type="bars" data-h="180" data-names="Solved,Open" data-series="[[2,1,0,3,1],[0,0,1,0,1]]" data-labels="Mon,Tue,Wed,Thu,Fri"></div></section></div>
```

**Limits and usage**
```html
<section class="d-plan"><div><h2>Sensors</h2><p>Probes that report soil and weather for your plots.</p><button class="d-btn">Upgrade</button></div><div><h3>Grower plan</h3><div class="d-limit"><i class="d-ring" style="--v:64"></i><span>Active probes</span><span>32 / 50</span></div><div class="d-limit"><i class="d-ring"></i><span>Exports</span><span class="muted">Unlimited</span></div></div></section>
```

**People table inside a card, danger card, banner**
```html
<div class="d-banner warn"><i data-i="alert"></i><div><b>Two probes are offline.</b> Readings stopped at 04:10.</div><button class="d-btn">Check them</button></div>
<section class="d-card" data-tabs><div class="d-bar"><div class="d-tabs"><button class="on" data-tab="a">People</button><button data-tab="b">Invites</button></div><button class="d-btn">Invite</button></div><div data-pane="a"><table class="d-table plain"><thead><tr><th>Name</th><th class="opt">Role</th><th class="act"></th></tr></thead><tbody><tr><td><div class="who"><div><b style="font-weight:600">Ana Prieto</b><small>Joined in March</small></div></div></td><td class="opt"><span class="d-badge">Owner</span></td><td class="act"><button class="d-more" aria-label="Actions"><i data-i="more"></i></button></td></tr></tbody></table></div><div data-pane="b" hidden><p class="muted" style="margin:0">No open invites.</p></div></section>
<section class="d-card bad text"><h2>Close this farm</h2><p>Deletes plots and readings for everyone. This cannot be undone.</p><footer><button class="d-btn danger">Close farm</button></footer></section>
```

**Empty state.** Every list needs one. The object is drawn live; pick by meaning: `columns slabs rings orb blades discs capsules helix arches gem` (meanings and custom forms: `objects.md`; here register them with `Console.form(name, glsl)`). Title "No … yet", two short lines, one button.
```html
<div class="d-empty"><div class="art"><canvas data-form="discs"></canvas></div><h2>No harvests yet</h2><p>Log a harvest to compare yields between plots and seasons.</p><button class="d-btn primary"><i data-i="plus"></i>Log harvest</button></div>
```

**Steps** (set-up, import, onboarding). Current step `on`, finished `done`, later ones `next`:
```html
<ol class="d-steps"><li class="on"><h2>Name the plot</h2><p>Use the name your crew already says.</p><label class="d-field"><span>Name</span><input class="d-input" placeholder="North field"></label><button class="d-btn primary" style="margin-top:24px">Continue</button></li><li class="next"><h2>Pair a probe</h2><p>Hold the button until the light turns white.</p></li></ol>
```

**Gallery** (things known by sight): `<div class="d-gallery"><a href="#"><div class="pic">drawing or image</div><div class="cap"><div><b>Name</b><small>short-id</small></div><span class="d-badge">Draft</span></div></a></div>`

**Drawer** for secondary reading beside the list; same opening as a dialog (`data-open="#id"`):
```html
<dialog class="d-drawer" id="dr"><h2>Probe 14</h2><dl class="d-facts" style="--n:2"><div><dt>Battery</dt><dd>82%</dd></div><div><dt>Last reading</dt><dd>4min ago</dd></div></dl></dialog>
```

**Full-screen editor:** replaces the whole `.d-app` content. A 60px top row (kind / **name** + state badge in the centre, actions right), a 64px icon rail, a canvas with a large rounded top-left corner, an optional floating panel.
```html
<div class="d-app editor"><div class="d-edtop"><a class="d-btn icon" href="#" aria-label="Back" style="border:0;background:none"><i data-i="home"></i></a><div class="d-crumb"><i data-i="flow"></i>Schedules <span>/</span> <b>Dry week</b> <span class="d-badge">Draft</span></div><div><button class="d-btn">Test</button><button class="d-btn primary">Turn on</button></div></div><nav class="d-rail"><button class="d-btn icon" aria-label="Edit"><i data-i="edit"></i></button></nav><div class="d-canvas"><div class="d-panel"><h3 style="font:600 14px/20px var(--font)">Rule</h3><div class="d-prop"><span>Start at</span><input class="d-input mono" value="05:30"></div></div></div></div>
```

**More:** `.d-seg` (icon or word switch), `.d-meter`, `.d-code` (id with copy), `.d-pre` (code or raw record; only if users read it), `.d-legend`, `.d-row2` (two fields side by side), `aria-invalid` + `<small class="err">` for field errors, `data-toast`, `Console.toast('Saved')`.

**Icons:** tick check plus minus close more menu search filter download upload copy edit trash link out refresh send | home inbox doc clipboard book list table stack panels grid layers box tag image camera photo video play | user users team chat bell phone monitor | calendar clock timer | map globe building truck | card coin chart bars bars3 | shield lock key alert help info bulb gear sliders logout | leaf drop flame bolt cup heart star award spark tool hand cursor flow branch code sun eye. Add one with `Console.icon('kiln','<path d="..."/>')` in a script after the runtime and before the page finishes loading.

## 7. Phone and states
Built in: below 860px the sidebar becomes a drawer behind a menu button (the runtime adds the bar), stats and facts go to two columns, columns with class `opt` hide. Mark every column except name, status and actions as `opt`. Wrap a table that must keep all columns in `.d-scroll`.
Keyboard: visible focus, `/` jumps to search, arrows move in menus, Esc closes. Do not remove outlines.
