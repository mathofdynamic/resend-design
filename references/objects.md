# Studio objects

`assets/studio.js` contains a small renderer. It draws a dark, softly lit 3D form into any `<canvas data-form="…">`. The hero object is neutral black. Inside a `.tile` the same form also receives light from below in `--c` (default: the accent).

| Form | Reads as | Good for |
|---|---|---|
| `columns` | towers, a skyline, bars | property, cities, data, logistics, energy |
| `slabs` | layers, a stack, pages | records, documents, platforms, publishing, materials |
| `rings` | orbits, cycles, a gyroscope | time, travel, coordination, fitness, science |
| `orb` | a globe, a planet, a grooved ball | global reach, analytics, focus, audio |
| `blades` | a turbine, a flower, a shutter | automation, energy, cameras, wellness |
| `discs` | coins, plates, records | finance, food, music, manufacturing |
| `capsules` | pills, cells, batteries | health, chemistry, messages, power |
| `helix` | a spiral stair, DNA | learning, growth, biotech, craft |
| `arches` | doorways, a bridge, a rainbow | hospitality, architecture, children, clinics |
| `gem` | cut stones, a stacked prism | luxury, security, membership |

Choose by meaning. Use a different form for each tile on a page, and never repeat the hero form in a tile.

## Options
`data-yaw="34"` and `data-pitch="28"` turn it (degrees), `data-zoom="1"` scales it, `data-seed="0"` changes heights and finishes, `data-still` stops the slow drift. In the hero, `data-lit=".5"` adds a little accent light from below; the default is 0.
Give a meaningful canvas `role="img"` and an `aria-label`. Objects drift a few degrees only on fast graphics hardware and never with reduced motion. Without WebGL a plain shaded sphere is shown.

## Your own form
A form is one GLSL function that returns the distance to a surface. Keep it within a radius of about 1.6. Helpers: `rbox(p, halfSize, cornerRadius)`, `rot(angle)`, `h1(number)` (a random value), `seed`. Set `id` to give parts different finishes.

Put this after the pasted runtime:
```html
<script>
Studio.form('cup', `float map(vec3 p){
  float r = length(p.xz);
  float wall = max(abs(r - .85) - .09, abs(p.y) - .85) - .04;          // body
  float base = max(r - .85, abs(p.y + .82) - .07) - .03;
  vec2 h = vec2(length(p.xy - vec2(1.0, .05)) - .45, p.z);               // handle
  float hand = max(length(h) - .11, .82 - r);
  float d = min(min(wall, base), hand);
  id = hand <= d ? 4. : 2.;
  return d * .9;
}`);
</script>
```
Then use `<canvas data-form="cup">`. If a shape looks torn, multiply the returned distance by .7. If the browser console shows a shader error, fix it or use a built-in form.
