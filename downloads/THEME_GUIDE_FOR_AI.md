# How to create a DiceTray theme: instructions for an AI agent

You are helping a person create their own theme for **DiceTray**, an Android app that rolls 3D dice for pen-and-paper role-playing games. This document contains everything you need. You do not need the app or its source code.

**What you deliver:** exactly one JSON file named `<id>.json`. The person copies it to their phone and imports it in the app. There is no build step and nothing else to supply.

**How to use this document:** read sections 1 to 3 first, design with sections 4 to 7, then run or work through the checks in section 8 before you hand over the file. The words *must* and *rejected* mean that the app refuses the file otherwise.

---

## 1. What a theme is

The app shows a wooden dice tray from above, filling the whole screen. Everything is drawn in 3D by the app itself. A theme is a set of colours and amounts that tell the app how to paint this scene, plus one emblem.

What the person sees, and which part of the file controls it:

| On the screen | Controlled by |
|---|---|
| Floor of the tray: wooden planks with cracks, knots, dents, nails | `tray` |
| Wooden frame around it. Its broad top beam carries the result of the roll as lettering | `tray.frame`, lettering `text.rail` |
| Metal plates with rivets on the four corners of the frame | `tray.metal` |
| Emblem burnt into the middle of the floor | `emblem`, `tray.brand` |
| Cloth pouch tied with a cord, lying in the lower right corner, with the emblem stitched on it | `pouch`, `emblem` |
| The opened pouch: a cloth hem around a dark lining on which the dice for choosing lie, with their names | `pouch`, `text.main` |
| Menus and the panel for choosing themes | `text` |
| Colour and mood of the light; one lamp shines from the upper left | `light` |
| The dice that come with the theme, and what they sound like | `dice` |

**A theme cannot change:** the shape of the tray, pouch or dice, the layout, fonts, sound files, animations, or the fact that the tray is wood. There are no background images or textures. If the person asks for one of these, say so and offer the closest thing a theme can do. Unknown entries in the file are ignored, so do not invent any.

---

## 2. Rules of the format

1. Plain JSON, UTF-8, at most 2 MB. No comments, no trailing commas, no text or Markdown fences around it.
2. Colours must be strings of the form `"#RRGGBB"`: a hash and exactly six hex digits. Not allowed: `#RGB`, `#RRGGBBAA`, colour names, `rgb(...)`.
3. Amounts must be numbers, not strings, within the stated range. A value outside the range is rejected, not clamped.
4. Names of entries are case-sensitive.
5. All five blocks `tray`, `light`, `pouch`, `text`, `dice` and the entries marked *required* must be there. `emblem` is optional but a theme without it looks unfinished.

## 3. A complete, working example

Copy this structure. It imports as it is.

```json
{
  "format": 1,
  "id": "moonwell",
  "name": { "en": "Moonwell", "de": "Mondbrunnen" },
  "tray": {
    "floor": "#5B6470",
    "frame": "#39414E",
    "metal": "#A9B4C4",
    "plank": 1.6,
    "cracks": 0.7,
    "knots": 0.5,
    "wear": 0.5,
    "holes": 0,
    "rings": 0,
    "scorch": 0.1,
    "moss": 0.4,
    "mossColor": "#3E6A5C",
    "glow": "#58D8E8",
    "brand": 0.85
  },
  "light": { "key": "#DCE6FF", "ambient": "#8C9CC0", "strength": 1.05, "vignette": 0.6 },
  "pouch": { "cloth": "#2C3A6A", "lining": "#1C2444", "thread": "#D8E2F6", "cord": "#A9B4C4" },
  "text": {
    "rail": "#E6EEFF",
    "railShadow": "#0C101C",
    "accent": "#9CC4F6",
    "onAccent": "#0C1A30",
    "panel": "#262E46",
    "main": "#EEF2FC",
    "dim": "#AAB6D0"
  },
  "emblem": [
    "M62,12 A40,40 0 1,0 62,88 A39,39 0 0,1 62,12 Z",
    "M72,34 L76,46 L88,50 L76,54 L72,66 L68,54 L56,50 L68,46 Z"
  ],
  "dice": { "material": "MARBLE", "body": "#D6DEEE", "second": "#7484A8", "ink": "#1C2650", "pips": false }
}
```

---

## 4. Every entry explained

### Top level

| Entry | Rule |
|---|---|
| `format` | *Required.* Always the number `1`. |
| `id` | *Required.* 1 to 40 characters: lower-case `a-z`, digits, `-`, `_`. No spaces, capitals or umlauts. Importing a theme with the same `id` **replaces** the earlier one, so keep the `id` when you revise a theme and choose a new, specific one for a new theme. The `id` also decides where cracks, knots and dents fall: if the person dislikes their position, a different `id` rearranges them. |
| `name` | *Required.* A text, or an object with one text per language, keyed by two-letter code: `{"en": "…", "de": "…"}`. The app uses the language of the phone, else `en`. Always include `en`. Longer than 40 characters is not rejected but cut off; aim for 18 or fewer, because it stands in two short lines under a small picture. |

### `tray`: the wood

| Entry | Range | Default | What it does |
|---|---|---|---|
| `floor` | colour | *required* | Colour of the planks. Also tints the light that falls on the dice from below. |
| `frame` | colour | *required* | Colour of the frame. Should be clearly darker than the floor, so that the tray looks deep and the lettering on it can be read. |
| `metal` | colour | *required* | Corner plates. Rendered as real metal with darker stains. Brass `#C08A38`, copper `#A8703A`, iron `#6F7780`, silver `#C9D6DE`. |
| `plank` | 0.8 to 4 | 1.8 | Width of a plank. The floor is about 7 wide when the phone is held upright: 1.8 gives about four planks, 1.2 narrow boards, 3 very broad ones. |
| `cracks` | 0 to 1 | 0.6 | Number of cracks along the grain, and of fine hairline cracks. The app is meant to show old, used wood; below 0.4 it starts to look new. |
| `knots` | 0 to 1 | 0.4 | Number of knots, around which the grain bends. |
| `wear` | 0 to 1 | 0.5 | Dents, scratches, chipped edges and paler, worn patches. Also wears away parts of the burnt emblem: above 0.7 only with a bold emblem without fine detail. |
| `holes` | 0 to 1 | 0 | Bullet holes with splintered edges. |
| `rings` | 0 to 1 | 0 | Round stains left by wet glasses. |
| `scorch` | 0 to 1 | 0 | Large patches of soot. |
| `moss` | 0 to 1 | 0 | Growth creeping out of the gaps and cracks. With another colour it becomes snow, frost, sand, rust, mould or blood. |
| `mossColor` | colour | black | Colour of that growth. Set it whenever `moss` is above 0. |
| `glow` | colour or `null` | `null` | Light shining out of parts of the deepest cracks and gaps: embers, lava, magic, ice. Black and `null` both mean no glow. |
| `brand` | 0 to 1 | 0.8 | How deeply the emblem is burnt into the floor. |

`cracks`, `knots` and `wear` are the basis of every old table. From the special traces `holes`, `rings`, `scorch`, `moss` and `glow` choose one to three that tell the story of the place, and leave the others at 0. All of them together look like dirt.

### `light`: the mood

| Entry | Range | Default | What it does |
|---|---|---|---|
| `key` | colour | *required* | Colour of the lamp. Keep it pale, with every channel at `90` (hex) or above; a saturated lamp drains the colours of everything it lights. Candle `#FFDDB0`, daylight `#FFF4E4`, moon `#D8E6FF`. |
| `ambient` | colour | *required* | Colour of the shadows and of the light from all around. A muted middle tone; a hue different from `key` gives depth. |
| `strength` | 0.4 to 1.8 | 1.0 | Brightness of all light. 0.9 to 1.2 is the useful range; above 1.3 pale dice burn out. |
| `vignette` | 0 to 1 | 0.5 | How dark the edges get. 0.4 is open and friendly, 0.7 a dungeon. Above 0.8 dice near the lower right corner become hard to read. |

### `pouch`: the cloth

| Entry | Rule | What it does |
|---|---|---|
| `cloth` | *required* | Outside of the pouch. Should stand out from `tray.floor`, because the pouch lies on it and the person has to find it. |
| `lining` | *required* | Inside of the opened pouch. The dice for choosing and their names (`text.main`) lie on it: keep it clearly darker than the names, usually a dark shade of `cloth`. |
| `thread` | *required* | Embroidery of the emblem, and the seam along the hem. Must contrast with `cloth`, or the emblem disappears. |
| `cord` | *required* | Drawstring and its two beads. |

### `text`: lettering and menus

| Entry | Used for | Must be readable on |
|---|---|---|
| `rail` | Result and hints on the top beam, and the two buttons there. Shown like inlaid metal with a light upper edge | `tray.frame` |
| `railShadow` | Dark edge of that lettering | (dark, almost black shade of the frame) |
| `accent` | Main button, number badges, selected things, headings of rolls | `panel` |
| `onAccent` | Text on the main button and on badges | `accent` |
| `panel` | Background of menus and of small labels | (see below) |
| `main` | Normal text | `panel` **and** `pouch.lining` |
| `dim` | Less important text | `panel` |

All are *required*. `panel` should be dark but not nearly black: no darker than about `#212121`, because some phones turn darker backgrounds into pure black. Because `main` is used on both `panel` and `lining`, both must be dark if `main` is light.

### `dice`: the matching set

| Entry | Rule |
|---|---|
| `material` | *Required.* One of the ten names in section 6. |
| `body` | *Required.* Main colour. |
| `ink` | *Required.* Colour of the numbers. |
| `second` | Second colour. Only MARBLE, GALAXY, LAVA and BONE use it, see section 6. If it is missing, `body` is used instead and these four look flat, so always set it for them. |
| `pips` | `true` shows dots instead of numbers on the six-sided die. Default `false`. |

The person can later change the dice in the app; these are what the theme starts with.

---

## 5. The emblem

The emblem is **one flat shape without colours**. The app burns it into the middle of the floor, about 85 % of the floor's width across, and stitches it about 2 cm large on the pouch. So it must work both large and tiny.

**Preferred form: SVG path data**, as one string or a list of strings.

- The drawing area is a square of 100 × 100. `0,0` is the top left corner, x grows to the right and **y grows downwards**. Anything outside is cut off. Fill the area: the shape should span at least 80 units in one direction, at most from 3 to 97, centred on `50,50`.
- Only the text of the `d` attribute is allowed. No `<svg>`, no `transform`, no other tags.
- Commands: `M L H V C S Q T A Z`, capital for absolute and small for relative coordinates. Start each string with `M` and end every outline with `Z`.
- Separate all numbers with a comma or space, **also the two flags of an arc**: `A40,40 0 1,0 62,88`. Compressed forms like `a40 40 0 1062 88` are not understood.
- **Only filled areas are drawn. There are no lines or strokes.** Draw a line as a thin, closed four-cornered shape; draw a ring as two circles.
- Each string is filled by the even-odd rule: an outline inside another outline *of the same string* becomes a hole. Different strings are laid over each other and never cut holes. So: put a shape and its holes into one string, and put shapes that touch or overlap into separate strings.
- At most 400 strings.

Ready-made pieces:

```text
Full circle, centre 50,50, radius 48:   M2,50 A48,48 0 1,0 98,50 A48,48 0 1,0 2,50 Z
Ring, 2 wide (one string):              M2,50 A48,48 0 1,0 98,50 A48,48 0 1,0 2,50 Z M4,50 A46,46 0 1,0 96,50 A46,46 0 1,0 4,50 Z
Line from 20,30 to 80,30, 3 wide:       M20,28.5 L80,28.5 L80,31.5 L20,31.5 Z
```

How to make it look good:

- One bold, symmetrical silhouette that can be recognised in one second: a beast's head from the front, a weapon, a plant, a crown, a skull, a rune. A thin ring around it helps to tie loose parts together.
- Main shape: no part thinner than 4. Secondary detail: at least 1.5. Finer detail vanishes on the pouch and is eaten away by the wear of the wood.
- For symmetry, write down the points of the left half and mirror them: `x` becomes `100 - x`, in reverse order.
- Details such as eyes are holes in the shape, not separate dark shapes.
- If you can run code, calculate stars, rings and repeated parts instead of guessing them, and look at the result as a picture (section 8 does this for you).

**Other form: one PNG** as `"data:image/png;base64,…"`, a single string, at most 2048 × 2048 pixels (512 × 512 is enough). Only its transparency counts: opaque pixels are the emblem, all colours are ignored. The background must be transparent; a picture with a filled background becomes a solid square.

---

## 6. Dice materials

| `material` | Look | `second` | Sound |
|---|---|---|---|
| `PLASTIC` | Smooth, opaque, shiny | not used | wood |
| `BONE` | Aged ivory with fine cracks | stains, cracks, worn edges | wood |
| `WOOD` | Rings and grain | not used | wood |
| `MARBLE` | Polished stone with veins | veins and clouds | stone |
| `STONE` | Rough, matt. **Bright, saturated `ink` glows like a rune**, dark `ink` looks chiselled | not used | stone |
| `LAVA` | Dark rough crust with glowing cracks | the glow | stone |
| `GEM` | Transparent, faceted, strong colour | not used | glass |
| `GALAXY` | Night sky with clouds and stars | clouds of light | glass |
| `NEON` | Dark die with shining edges in the colour of `ink` | not used | glass |
| `METAL` | Brushed metal. `body` is the metal's colour | not used | metal |

Settings that are known to work:

| Set | material | body | second | ink |
|---|---|---|---|---|
| Ruby | GEM | `#B8102C` | | `#FFE3A0` |
| Emerald | GEM | `#12A862` | | `#FFE9B8` |
| Gold | METAL | `#E8B04A` | | `#2A1804` |
| Steel | METAL | `#B4BCC6` | | `#14181E` |
| Old bone | BONE | `#EADBB4` | `#9A6A34` | `#7A1512` |
| Glowing rune | STONE | `#7C8590` | | `#7DEBFF` |
| White marble | MARBLE | `#F1EEE8` | `#6C7078` | `#9A7420` |
| Galaxy | GALAXY | `#141040` | `#D04CC8` | `#FFFFFF` |
| Walnut | WOOD | `#8A5530` | | `#F6E3BC` |
| Neon | NEON | `#10121C` | | `#3DF5E0` |
| Ember | LAVA | `#231A18` | `#FF5A12` | `#FFE0A0` |

The numbers are the most important thing in the whole app: people read them in a second from half a metre away. `ink` must contrast strongly with `body`, and with `second` where the material mixes both. The dice must also stand out from `tray.floor` **and** from `pouch.lining`, on which they lie in the opened pouch: by brightness or by a clearly different hue. Dark dice on a dark lining of the same hue disappear.

---

## 7. How to design a theme

1. **Find out what the person wants.** If they gave a clear idea, start. If not, ask at most three things: the place or world, the mood (dark or bright, warm or cold), and what the emblem should show. Do not ask for hex values.
2. **Write the story of the tray in one sentence**, for example "a smuggler's table in a damp harbour cellar". It decides the wood, the damage, the metal, the cloth and the light. Every entry should follow from it.
3. **Choose one leading colour and one opposite.** Wood, frame, lining and panel belong to one quiet family. The pouch or the dice carry the strong colour. The accent appears only in small amounts: thread, lettering, button.
4. **Choose the light last** and let it bind everything together: warm light for fire and taverns, cold for crypts, ice and moonlight.
5. **Check the contrasts** (section 8) and correct the text colours, not the wood.

Colours on the wood appear roughly as given, tinted by the lamp and often a little lighter. Measured in the app: floor `#A9713F` under warm light appears as about `#BB7D47`, `#5E3322` under candlelight as `#714238`, `#6B6152` under cold light as `#63615C`. On cloth and dice, saturated colours come out stronger than in the file, blue most of all, so choose them a little greyer than you want them. Pure, saturated or very dark wood looks artificial; stay near real wood that is stained, bleached, burnt or frozen.

Starting points (floor / frame / damage / light / cloth / dice):

| Place | Idea |
|---|---|
| Dragon's lair | charred red-brown / nearly black red / `cracks` 0.75, `scorch` 0.85, `glow` orange / candle / crimson with gold thread / GEM ruby |
| Dungeon | grey oak / dark grey / `cracks` 1, `wear` 0.8, `moss` 0.6 green / cold, `vignette` 0.7 / slate blue / STONE with glowing ink |
| Wild West saloon | honey pine / red-brown / `holes` 0.7, `rings` 0.8, `wear` 1 / warm, open / tan with dark red thread / BONE |
| Frozen north | bleached grey-blue / blue-grey / `moss` 0.5 white as frost, `glow` ice blue / white-blue / pale linen with blue thread / GEM pale blue |
| Elven forest | pale silver-brown / deep green-brown / `knots` 0.8, `moss` 0.4 / soft green-gold / moss green / WOOD or GEM emerald |
| Pirate ship | tarred brown / black-brown / `wear` 0.7, `holes` 0.3, `rings` 0.5 / lantern / faded black with bone thread / METAL gold |
| Haunted manor | dusty violet-brown / black-violet / `cracks` 0.9, `scorch` 0.3 / pale, `vignette` 0.7 / plum / MARBLE black with silver ink |
| Starship | bleached grey / dark blue-grey / `wear` 0.4, `glow` cyan / neutral cold / graphite / NEON |

These are directions, not templates. Do not copy a built-in theme with other names.

**Originality:** a theme may be inspired by a game or a genre. Do not use official logos, trademarked emblems or protected product names in `emblem`, `id` or `name`, especially if the person wants to share the theme. Draw an own symbol and invent an own name.

---

## 8. Check the theme before you hand it over

If you can run Python, save the following as `check_theme.py` (it needs no packages) and run `python3 check_theme.py yourtheme.json`. Repair every `ERROR`, and every `WARNING` that you cannot justify. It also writes `yourtheme.preview.svg`, a flat colour sketch: **look at it** if you can view pictures, mainly for the emblem, large and small. If you need a PNG for that, use what is installed: a browser, `rsvg-convert`, Inkscape or ImageMagick.

```python
import base64, html, json, math, re, struct, sys

HEX = re.compile(r"#[0-9a-fA-F]{6}\Z")
COLOURS = {"tray": ["floor", "frame", "metal"], "light": ["key", "ambient"], "pouch": ["cloth", "lining", "thread", "cord"],
           "text": ["rail", "railShadow", "accent", "onAccent", "panel", "main", "dim"], "dice": ["body", "ink"]}
AMOUNTS = {"tray": {"plank": (.8, 4), **{k: (0, 1) for k in "cracks knots wear holes rings scorch moss brand".split()}},
           "light": {"strength": (.4, 1.8), "vignette": (0, 1)}}
OPTIONAL = {"tray": {"mossColor", "glow"}, "dice": {"material", "second", "pips"}}
MATERIALS = "PLASTIC MARBLE GEM METAL WOOD GALAXY STONE NEON LAVA BONE".split()
COUNT = dict(M=2, L=2, H=1, V=1, C=6, S=4, Q=4, T=2, A=7, Z=0)
errors, warnings = [], []

def lum(h):
    v = [int(h[i:i + 2], 16) / 255 for i in (1, 3, 5)]
    v = [c / 12.92 if c <= .03928 else ((c + .055) / 1.055) ** 2.4 for c in v]
    return .2126 * v[0] + .7152 * v[1] + .0722 * v[2]

def contrast(a, b):
    a, b = sorted((lum(a), lum(b)), reverse=True)
    return (a + .05) / (b + .05)

def curve(q):
    out = []
    for s in range(1, 16):
        b = q
        while len(b) > 1: b = [(u[0] + (v[0] - u[0]) * s / 16, u[1] + (v[1] - u[1]) * s / 16) for u, v in zip(b, b[1:])]
        out.append(b[0])
    return out

def arc(x1, y1, rx, ry, turn, large, sweep, x2, y2):
    rx, ry, f = abs(rx), abs(ry), math.radians(turn)
    if not rx or not ry or (x1, y1) == (x2, y2): return []
    co, si = math.cos(f), math.sin(f); dx, dy = (x1 - x2) / 2, (y1 - y2) / 2
    u, v = (co * dx + si * dy) / rx, (co * dy - si * dx) / ry; m = u * u + v * v
    if m > 1: rx, ry, u, v, m = rx * m ** .5, ry * m ** .5, u / m ** .5, v / m ** .5, 1
    h = (1 / m - 1) ** .5 * (-1 if large == sweep else 1); cu, cv = h * v, -h * u
    a = math.atan2(v - cv, u - cu); b = math.atan2(-v - cv, -u - cu) - a
    if sweep and b < 0: b += 2 * math.pi
    if not sweep and b > 0: b -= 2 * math.pi
    mx, my = (x1 + x2) / 2, (y1 + y2) / 2; out = []
    for s in range(1, 24):
        p, q = rx * (cu + math.cos(a + b * s / 24)), ry * (cv + math.sin(a + b * s / 24)); out.append((co * p - si * q + mx, si * p + co * q + my))
    return out

def difference(a, b):
    """Visible difference of two colours (CIE Lab distance), counts brightness and hue."""
    def lab(h):
        v = [int(h[i:i + 2], 16) / 255 for i in (1, 3, 5)]; v = [c / 12.92 if c <= .04045 else ((c + .055) / 1.055) ** 2.4 for c in v]
        x, y, z = (sum(m * c for m, c in zip(row, v)) for row in ((.4339, .3762, .1899), (.2126, .7152, .0722), (.0177, .1095, .8728)))
        x, y, z = (t ** (1 / 3) if t > .008856 else 7.787 * t + 16 / 116 for t in (x, y, z)); return 116 * y - 16, 500 * (x - y), 200 * (y - z)
    return math.dist(lab(a), lab(b))

def end_points(d, n):
    """Checks one path string and returns points along its outline."""
    if not re.match(r"\s*M", d): errors.append(f"emblem {n}: must start with M")
    bad = re.sub(r"[MLHVCSQTAZmlhvcsqtaz0-9eE.,+\-\s]", "", d)
    if bad: errors.append(f"emblem {n}: unexpected characters {bad[:20]!r}")
    pts, x, y, x0, y0, ctrl, last = [], 0, 0, 0, 0, None, ""
    for sub in re.split(r"(?=[Mm])", d):
        if sub.strip(" ,\n") and not sub.strip(" ,\n").upper().endswith("Z"): warnings.append(f"emblem {n}: outline is not closed with Z: {sub.strip()[:30]}"); break
    for c, args in re.findall(r"([MLHVCSQTAZmlhvcsqtaz])([^MLHVCSQTAZmlhvcsqtaz]*)", d):
        a = [float(v) for v in re.findall(r"[+-]?(?:\d+\.?\d*|\.\d+)(?:[eE][+-]?\d+)?", args)]; k = COUNT[c.upper()]
        if (k == 0 and a) or (k and (not a or len(a) % k)): errors.append(f"emblem {n}: {c} has {len(a)} numbers, needs a multiple of {k}"); return pts
        if k == 0: x, y = x0, y0; continue
        for i in range(0, len(a), k):
            p, rel = a[i:i + k], c.islower()
            if c in "Hh": x = p[0] + (x if rel else 0)
            elif c in "Vv": y = p[0] + (y if rel else 0)
            else:
                if c in "Aa" and (p[3] not in (0, 1) or p[4] not in (0, 1)): errors.append(f"emblem {n}: the 4th and 5th number of an arc must be 0 or 1")
                old, up = (x, y), c.upper()
                x, y = p[-2] + (x if rel else 0), p[-1] + (y if rel else 0)
                if up == "A": pts += arc(*old, *p[:5], x, y)
                elif up in "CSQT":
                    q = [(p[j] + (old[0] if rel else 0), p[j + 1] + (old[1] if rel else 0)) for j in range(0, k - 2, 2)]
                    if up in "ST": q.insert(0, (2 * old[0] - ctrl[0], 2 * old[1] - ctrl[1]) if last in ("CS" if up == "S" else "QT") and ctrl else old)
                    ctrl = q[-1]; pts += curve([old, *q, (x, y)])
            last = c.upper()
            if c in "Mm" and i == 0: x0, y0 = x, y
            pts.append((x, y))
    return pts

path = sys.argv[1]
raw = open(path, "rb").read()
if len(raw) > 2_000_000: errors.append("file is larger than 2 MB")
try:
    t = json.loads(raw.decode("utf-8-sig"))
    if not isinstance(t, dict): raise ValueError("the outermost thing must be one { } object")
except ValueError as e: sys.exit(f"ERROR not valid JSON: {e}\nThe app will REJECT this file.")
if t.get("format") != 1 or isinstance(t.get("format"), bool): errors.append("format must be 1")
if not re.match(r"[a-z0-9_-]{1,40}\Z", str(t.get("id", ""))): errors.append("id: only a-z 0-9 - _ and 1 to 40 characters")
names = t.get("name"); names = names if isinstance(names, dict) else {"en": names}
if not isinstance(t.get("id"), str): errors.append("id must be a text in quotes")
if not names or not all(isinstance(v, str) and v.strip() for v in names.values()): errors.append("name is missing or empty")
elif "en" not in names: warnings.append("name: no English text (en)")
for k, v in names.items():
    if isinstance(v, str) and len(v) > 18: warnings.append(f"name {k}: {len(v)} characters, " + ("the app cuts it after 40" if len(v) > 40 else "too long for the space under the picture"))
for block, keys in COLOURS.items():
    b = t.get(block)
    if not isinstance(b, dict): errors.append(f"{block}: block is missing"); t[block] = {}; continue
    for k in keys:
        if not HEX.match(str(b.get(k))): errors.append(f"{block}.{k}: needs a colour #RRGGBB, found {b.get(k)!r}")
    for k, (lo, hi) in AMOUNTS.get(block, {}).items():
        v = b.get(k, lo)
        if isinstance(v, bool) or not isinstance(v, (int, float)) or not lo <= v <= hi: errors.append(f"{block}.{k}: needs a number from {lo} to {hi}, found {v!r}")
    for k in set(b) - set(keys) - set(AMOUNTS.get(block, {})) - OPTIONAL.get(block, set()): warnings.append(f"{block}.{k}: unknown entry, the app ignores it")
for k in set(t) - set(COLOURS) - {"format", "id", "name", "emblem"}: warnings.append(f"{k}: unknown entry, the app ignores it")
for b, k in (("tray", "mossColor"), ("tray", "glow"), ("dice", "second")):
    if k in t[b] and not (k == "glow" and t[b][k] is None) and not HEX.match(str(t[b][k])): errors.append(f"{b}.{k}: needs a colour #RRGGBB, found {t[b][k]!r}")
if t["dice"].get("material") not in MATERIALS: errors.append(f"dice.material: one of {', '.join(MATERIALS)}")
if t["dice"].get("material") in ("MARBLE", "GALAXY", "LAVA", "BONE") and "second" not in t["dice"]: warnings.append("dice.second: this material needs a second colour")
if isinstance(t["tray"].get("moss"), (int, float)) and t["tray"]["moss"] > 0 and "mossColor" not in t["tray"]: warnings.append("tray.mossColor is missing, the growth will be black")

if not isinstance(t["dice"].get("pips", False), bool): errors.append("dice.pips must be true or false, without quotes")
emblem = t.get("emblem") or []; emblem = [emblem] if isinstance(emblem, str) else emblem
if not isinstance(emblem, list) or not all(isinstance(e, str) for e in emblem): errors.append("emblem: needs one text or a list of texts"); emblem = []
if not emblem: warnings.append("no emblem")
if len(emblem) > 400: errors.append("emblem: more than 400 strings")
is_png = len(emblem) == 1 and str(emblem[0]).startswith("data:image/png;base64,")
if is_png:
    try:
        png = base64.b64decode(emblem[0].split(",", 1)[1], validate=True)
        if png[:8] != b"\x89PNG\r\n\x1a\n": raise ValueError("this is not a PNG")
        w, h, _, kind = struct.unpack(">IIBB", png[16:26])
        if max(w, h) > 2048 or not min(w, h): errors.append(f"emblem: PNG is {w} x {h}, at most 2048 x 2048 allowed")
        if w != h: warnings.append(f"emblem: PNG is {w} x {h}, the app will stretch it to a square")
        if kind not in (4, 6) and b"tRNS" not in png: warnings.append("emblem: PNG has no transparency and will become a solid square")
    except (ValueError, struct.error) as e: errors.append(f"emblem: damaged picture ({e})")
elif emblem:
    pts = [p for n, d in enumerate(emblem) for p in end_points(str(d), n)]
    if pts:
        xs, ys = zip(*pts)
        if min(xs + ys) < -.05 or max(xs + ys) > 100.05: warnings.append(f"emblem leaves the 100 x 100 area: x {min(xs):.0f} to {max(xs):.0f}, y {min(ys):.0f} to {max(ys):.0f}")
        if max(max(xs) - min(xs), max(ys) - min(ys)) < 70: warnings.append("emblem is small, let it fill the area")

if not errors:
    r, x, p, d = t["tray"], t["text"], t["pouch"], t["dice"]
    for name, a, b, least in (("text.rail on tray.frame", x["rail"], r["frame"], 4.5), ("text.railShadow and text.rail", x["railShadow"], x["rail"], 7),
                              ("text.main on text.panel", x["main"], x["panel"], 7), ("text.main on pouch.lining", x["main"], p["lining"], 4.5),
                              ("text.dim on text.panel", x["dim"], x["panel"], 4.5), ("text.accent on text.panel", x["accent"], x["panel"], 4.5),
                              ("text.onAccent on text.accent", x["onAccent"], x["accent"], 4.5), ("pouch.thread on pouch.cloth", p["thread"], p["cloth"], 2.5),
                              ("dice.ink on dice.body", d["ink"], d["body"], 2.5 if d["material"] == "STONE" else 4.5)):
        c = contrast(a, b); print(f"{'ok  ' if c >= least else 'LOW '} {c:4.1f} (at least {least}) {name}")
        if c < least: warnings.append(f"low contrast: {name}")
    if lum(x["panel"]) < .015: warnings.append("text.panel is nearly black, some phones will show it as pure black")
    if lum(r["frame"]) >= lum(r["floor"]): warnings.append("tray.frame is not darker than tray.floor")
    for name, a, b, least in (("dice.body and tray.floor", d["body"], r["floor"], 10), ("pouch.cloth and tray.floor", p["cloth"], r["floor"], 10),
                              ("dice.body and pouch.lining", d["body"], p["lining"], 25)):
        e = difference(a, b); print(f"{'ok  ' if e >= least else 'LOW '} {e:4.0f} (at least {least}) difference between {name}")
        if e < least: warnings.append(f"too similar: {name}")
    if min(int(t["light"]["key"][i:i + 2], 16) for i in (1, 3, 5)) < 0x90: warnings.append("light.key is too saturated or dark, keep every channel at 90 or above")
    shape = f'<image href="{emblem[0]}" width="100" height="100"/>' if is_png else "".join(f'<path fill-rule="evenodd" d="{e}"/>' for e in emblem)
    def die(cx, cy): return f'<rect x="{cx}" y="{cy}" width="44" height="44" rx="6" fill="{d["body"]}"/><text x="{cx + 22}" y="{cy + 32}" font-size="28" text-anchor="middle" fill="{d["ink"]}">6</text>'
    svg = f'''<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 560" width="620" height="560" font-family="serif" font-weight="bold">
<rect width="620" height="560" fill="{r["frame"]}"/><text x="20" y="58" font-size="48" fill="{x["rail"]}" stroke="{x["railShadow"]}" stroke-width=".6">27</text>
<text x="90" y="50" font-size="16" fill="{x["rail"]}">2D6: 5 + 4   D20: 18</text><rect x="20" y="85" width="280" height="455" rx="12" fill="{r["floor"]}"/>
<path d="M0,75 h70 v10 h-50 v50 h-20Z M320,75 h-70 v10 h50 v50 h20Z" fill="{r["metal"]}"/><g transform="translate(42,190) scale(2.36)" opacity=".75" fill="#140C08">{shape}</g>
{die(50, 110)}{die(180, 140)}<circle cx="245" cy="480" r="50" fill="{p["cloth"]}"/><rect x="215" y="420" width="60" height="9" rx="4" fill="{p["cord"]}"/>
<g transform="translate(217,453) scale(.56)" fill="{p["thread"]}">{shape}</g>
<rect x="335" y="85" width="270" height="215" rx="26" fill="{p["cloth"]}"/><rect x="341" y="91" width="258" height="203" rx="22" fill="none" stroke="{p["thread"]}" stroke-dasharray="7 4"/>
<rect x="357" y="107" width="226" height="171" rx="14" fill="{p["lining"]}"/>{die(375, 125)}{die(445, 125)}<text x="397" y="188" font-size="13" text-anchor="middle" fill="{x["main"]}">D6</text>
<rect x="375" y="225" width="190" height="38" rx="19" fill="{x["accent"]}"/><text x="470" y="250" font-size="18" text-anchor="middle" fill="{x["onAccent"]}">Roll</text>
<rect x="335" y="320" width="270" height="220" rx="16" fill="{x["panel"]}"/><text x="355" y="355" font-size="20" fill="{x["main"]}">{html.escape(names.get("en", ""))}</text>
<text x="355" y="382" font-size="13" fill="{x["dim"]}">Less important text</text><text x="355" y="408" font-size="13" fill="{x["accent"]}">Selected</text></svg>'''
    out = re.sub(r"\.json$", "", path) + ".preview.svg"; open(out, "w", encoding="utf-8").write(svg); print("sketch:", out)
for w in warnings: print("WARNING", w)
for e in errors: print("ERROR", e)
print("The app will REJECT this file." if errors else "No errors found: the app should accept this file.")
sys.exit(bool(errors))
```

If you cannot run code, go through this list by hand:

- [ ] Valid JSON, nothing around it; `format` is `1`; `id` has only `a-z 0-9 - _`
- [ ] Every colour is `#` plus six hex digits; every amount is a number within its range
- [ ] All required entries are there: 3 in `tray`, 2 in `light`, 4 in `pouch`, 7 in `text`, 3 in `dice`
- [ ] `material` is one of the ten names, in capitals
- [ ] Emblem: every string starts with `M`, ends with `Z`, has no strokes, stays within 0 to 100, holes are in the same string as their shape
- [ ] Contrast at least 4.5 : 1 for `rail` on `frame`, `dim` and `accent` on `panel`, `onAccent` on `accent`, `main` on `lining`, `ink` on `body` (2.5 is enough for glowing ink on STONE); at least 7 : 1 for `main` on `panel`; and for `railShadow` against `rail`; at least 2.5 : 1 for `thread` on `cloth`
- [ ] `frame` darker than `floor`; dice and pouch stand out from the floor, dice also from the lining; every channel of `light.key` is `90` or above; `panel` not darker than `#212121`

Say honestly what you have not checked. You cannot see the finished 3D picture; the sketch does not show wood grain, light or materials.

---

## 9. Hand it over

Give the person the file itself, if you can create files; otherwise the complete JSON in one code block with the hint to save it as `<id>.json`. Describe the theme in two or three sentences, and tell them how to import it:

1. Copy the file to the phone, for example into *Downloads*.
2. Open DiceTray and tap the **palette** at the top.
3. Scroll the row of themes to the end and tap **Import theme** (German: *Thema importieren*).
4. Choose the file. The theme is applied at once.

To change it later, edit the file, keep the `id` and import it again. The small × on the picture of an imported theme removes it.

Offer one round of corrections, and translate wishes into entries:

| The person says | Change |
|---|---|
| Too dark / too bright | `light.strength` by 0.1, `light.vignette` by 0.15, then `tray.floor` |
| Looks too clean / too dirty | `cracks`, `wear` up / `wear`, `scorch`, `moss` down |
| Emblem hardly visible | `brand` to 1, `wear` to 0.5 or less, bolder shape, lighter `floor` |
| Emblem on the pouch unreadable | more contrast between `thread` and `cloth`, fewer details |
| A crack or knot is in an ugly place | another `id` (then the old theme has to be removed by hand) |
| Numbers hard to read | `ink` lighter or darker, calmer material (PLASTIC, GEM, STONE), `second` closer to `body` |
| Dice sound wrong | another `material`, see section 6 |

### Messages of the app when a file is refused

The app shows "This is not a usable theme file (…)" with the reason in brackets:

| In the brackets | Meaning |
|---|---|
| `no JSON` | The text is not valid JSON: for example a missing bracket or quotation mark, or Markdown around it |
| `No value for floor` | The required entry `floor` (or the block of that name) is missing |
| `metal: "silver"` | This colour is not written as `#RRGGBB` |
| `wear: 1.5` | This amount is outside its range |
| `format: …`, `id: "…"`, `material: "…"`, `name` | This entry is wrong, see section 4 |
| `emblem: PNG must be at most 2048 x 2048` | Picture too large, or not a PNG |
| `Error in parsing M10,10 …` | Faulty path data in `emblem`; the text shows which string |
| `> 2 MB` | The file is too large |
