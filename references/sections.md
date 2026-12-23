# Section patterns

Classes come from `assets/studio.css`. The templates show most patterns in place; copy them from there. This file lists every pattern, when to use it, and the ones that are not in a template. All copy here is placeholder: rewrite it.

**Icon names:** `alert`, `arrow-right`, `arrow-up`, `award`, `bars`, `bell`, `bolt`, `book`, `box`, `branch`, `building`, `calendar`, `camera`, `card`, `chart`, `chat`, `check`, `chevron-down`, `chevron-right`, `chevrons`, `clipboard`, `clock`, `code`, `coin`, `copy`, `cup`, `cursor`, `doc`, `download`, `drop`, `eye`, `flame`, `flow`, `globe`, `hand`, `heart`, `home`, `in`, `inbox`, `key`, `layers`, `leaf`, `link`, `list`, `lock`, `map`, `menu`, `minus`, `monitor`, `more`, `no`, `phone`, `photo`, `play`, `plus`, `refresh`, `search`, `send`, `settings`, `shield`, `sliders`, `spark`, `star`, `table`, `tick`, `timer`, `tool`, `truck`, `user`, `users`, `video`, `x`. Add one with `Studio.icon('name', '<path d="…"/>')` (24px box, line only).

## Where each pattern lives
| Pattern | Class | Role | In template |
|---|---|---|---|
| Header, footer | `.top`, `.foot` | navigation; homepage footer adds `.lit` | all |
| Split hero | `.hero.home` | homepage promise + object | home |
| Centred hero | `.hero.product` + `.light.grid > s` | feature title + tile | feature |
| Page title | `.hero.page` | pricing, index and company pages | pricing |
| Rising hero | `.hero.rise` + `.aurora` | product page, launch | below |
| Lead-gen hero | `.hero.lead-gen` + `.form` | contact, demo, waitlist | below |
| Chapter panel | `.panel` + `.glow` | opens a new topic with a lit top edge | home |
| Names | `.logos` | customers, press, partners | home, pricing |
| Picker | `.pick` + `[data-tabs]` | 6 to 13 options that switch a window | home |
| Window | `.win` (`.app`, `.melt`) | product UI, documents, code | home, feature |
| Show cards | `.g2 > .show` | two features with a UI scene | home |
| Linked windows | `.link2` | cause and effect | home |
| Bare list | `.caps` | 6 or 9 small facts | home |
| Quote | `.quote` | one voice | home, feature |
| Tab cards | `.tabs > .tabcard` | three views of one window | home, feature |
| Quote strip | `.strip` | 4 or more voices | home |
| Text beside window | `.split`, `.split.rev` | one idea explained | feature |
| Charcoal cards | `.g3 > .card` | 3, 6 or 9 linked items | feature |
| Price callout | `.callout` | entry price on a feature page | feature |
| Plans, boxes, tables, questions | `.plans`, `.box`, `.cmp`, `.faq` | pricing | pricing |
| Serif close + ghost name | `.d2`, `.ghost` | homepage ending | home |
| Mark close | `.end` + `.tile.mark` | ending of every other page | feature, pricing |

Rhythm: put a boxed section next to an unboxed one, and a centred head next to a left-aligned one. Never place two identical patterns in a row.

## Rising hero
Accent light behind a window that comes up from below.
```html
<section class="hero rise"><div class="aurora"></div><div class="light"></div><div class="wrap">
  <h1 class="d2">From seed<br>to harvest</h1><p class="lead">Plan every bed, crew and delivery on one map.<br>Works in the field without a signal.</p>
  <div class="btns"><a class="btn" href="#">Get started<i data-i="chevron-right"></i></a><a class="btn quiet" href="#">See a farm<i data-i="chevron-right"></i></a></div>
  <div class="win app melt" style="height:590px"><div class="beam"></div><div class="in shell">…sidebar and main, as in template-home.html…</div></div>
</div></section>
```
The aurora is 650px high. The window top should meet its lower edge: with a two-line title the default spacing does this.

## Lead-gen hero
```html
<section class="hero lead-gen"><div class="wrap">
  <div><h1 class="d2">Your next<br>big season</h1><p class="lead" style="max-width:560px">Field planning for large growers. One place for crews, crops and buyers, with a person to help you move.</p>
    <ul class="facts"><li><b>Hollin Farms</b>900 hectares planned</li><li><b>Redbank</b>Moved over in one week</li><li><b>Osier Co</b>Trusted by three regions</li></ul></div>
  <form class="form"><div class="sheen" style="--x:80%;width:200px"></div>
    <label>Your email address<input type="email" placeholder="Enter your email" required></label>
    <label>Your farm or company<input placeholder="Enter the name"></label>
    <label>How much land do you manage?<select><option>Select a size</option><option>Under 100 hectares</option></select></label>
    <label>Anything else you'd like to mention?<textarea placeholder="Tell us what you need help with"></textarea></label>
    <button class="btn s">Request a call<i data-i="chevron-right"></i></button></form>
</div></section>
```

## Big figures
Four at most, no boxes, one note below.
```html
<section class="sec gap-l"><div class="wrap"><div class="head c"><h2 class="h2 tight">Built for mornings<br>that can't wait</h2><p class="lead">Crews see the plan before they reach the gate.</p></div>
  <div class="stats"><div class="stat"><span><i data-i="phone"></i>Phone</span><b>0.7s</b></div><div class="stat"><span><i data-i="monitor"></i>Office</span><b>1.2s</b></div><div class="stat"><span><i data-i="send"></i>Text</span><b>2.2s</b></div></div>
  <p class="body" style="text-align:center;margin-top:40px">Median time for a change to arrive, last 7 days.</p></div></section>
```

## Dotted three-column figures / hairline grid
`.hair` draws only the inner lines. 3, 6 or 9 cells. Add `.dots` on the section for the dotted field.
```html
<section class="sec dots gap-l"><div class="wrap mid"><div class="head c"><h2 class="h2 tight">A clean break<br>from paper</h2><p class="lead">Farm the way you want, finally.</p></div>
  <div class="hair"><div><h3 class="h4">Quick</h3><div class="stat"><b>&lt; 13min</b></div><p class="body">When you write, we are there. Urgent questions get an answer in minutes.</p></div>
    <div>…</div><div>…</div></div></div></section>
```
Without `.stat` the same grid lists use cases or next steps; end a cell with `<a class="more">`.

## Growth chart
One white line, grey rivals or past years, three gridlines, 12px labels. Width 1024.
```html
<svg viewBox="0 0 1024 400" fill="none" style="width:100%"><defs><linearGradient id="g" x1="0" y1="0" x2="0" y2="1"><stop stop-color="#fff" stop-opacity=".2"/><stop offset="1" stop-color="#fff" stop-opacity="0"/></linearGradient></defs>
  <g stroke="#fff" stroke-opacity=".1"><path d="M0 90H1024M0 180H1024M0 270H1024M0 360H1024"/></g>
  <path d="M0 330C200 300 300 290 420 230S640 200 760 90s160-60 240-60V360H0z" fill="url(#g)"/><path d="M0 330C200 300 300 290 420 230S640 200 760 90s160-60 240-60" stroke="#fff" stroke-width="2"/><circle cx="1000" cy="30" r="6" fill="#fff"/>
  <path d="M0 338C300 330 500 300 1000 240" stroke="#666"/><g fill="#6f7476" font-size="12" font-family="Inter"><text y="84">60k</text><text y="174">40k</text><text y="264">20k</text></g></svg>
```

## Seals
Round outlines for certificates, memberships or guarantees, beside a left-aligned headline.
```html
<section class="wrap" style="padding-block:96px"><div class="split" style="grid-template-columns:1fr auto"><div><h2 class="h2">Certified and<br>inspected.</h2><p class="lead" style="max-width:420px">Every site is checked twice a year by people from outside the company.</p></div>
  <div class="seals"><div class="seal"><span>SOIL<br>GRADE A</span>Soil board</div><div class="seal"><span>WATER</span>River trust</div></div></div></section>
```

## Story cards
The only flat colour on the site. Use three cards: charcoal, accent, and a pale relative with dark text. Keep the words large and the rest empty. Let the row run to 24px from the page edges (`max-width:1440px;margin:0 auto;padding:0 24px`) under a centred head, with one centred button below.
```html
<div class="g3" style="gap:16px"><a class="story" href="#"><span class="name">Hollin Farms</span><h3>Harvest planned from a tractor seat</h3><span class="more">Read story<i data-i="arrow-right"></i></span></a>
<a class="story" style="--c:var(--accent);--t:#fff" href="#">…</a><a class="story" style="--c:color-mix(in oklab,var(--art-2) 35%,white);--t:#111" href="#">…</a></div>
```

## Index pages (articles, stories, people)
`.hero.page` title, then `.filters` (`<button class="f on">All</button>`), then a grid of `.win` covers: 24px radius, dark art inside, title below in `.h4`, date in `.small`. No card around the text.

## Articles and legal text
640px column. Title `.d2` centred with the date above in `.body`. Text 16/28 in `rgba(241,247,254,.71)`, bold words and links in white, `h2` 24/32 weight 600 Inter.

## Window contents
- **App:** `.shell` with `.side` and `.main`; `.kpis`, `.plot`, `.rows`, `.tag`.
- **Flow:** `.node` joined by `.wire`.
- **Document or message:** a white or black sheet inside `.win.app.melt`.
- **Plan, menu, timetable, recipe, script:** `.code.num` with one `<span>` per line. `<s>` dims a word, `<b>` is white, `<u>` is accent.
- **Conversation:** 14px mono or sans lines, input at the bottom.
Long windows use `.melt` so the last rows fade out. Never crop hard in the middle of a row.
