# AZURE · Penthouse 42

Single-file scroll-scrubbed landing page. No build step, no frameworks —
all CSS and JS are inline in `index.html`.

**Live:** https://ittazazsaeed9.github.io/azure-penthouse-42/

GitHub Pages serves `206 Partial Content` for byte-range requests, which is
what the scrub needs — verified against the deployed video. Locally you still
need `serve.py`, because `python -m http.server` does not.

## The idea

**Minimal, cool, premium.** No accent colour anywhere — the palette is one cool
neutral ramp from near-black `#0A0B0C` to cool white `#EDEEF0`. All warmth and
all colour come from the photography. Restraint is the luxury signal; an accent
would undo it. Instrument Serif for display (large, italic for emphasis), Inter
at 200-300 with wide tracking for everything else, and slow
`cubic-bezier(.16,1,.3,1)` easing throughout.

**Every section responds to input:**

| Section   | Interaction |
|-----------|-------------|
| Hero      | scroll-scrubbed film; masked line-reveal on load |
| Statement | words light one by one, driven by scroll position |
| Detail    | hover a line, imagery follows the cursor |
| Numbers   | count up on entry, eased not linear |
| Plan      | hover **or keyboard-focus** a room to light it and read its area |
| Process   | hover/focus expands each step |
| Gallery   | card list synced to one large image — hover/click/arrow keys |
| Viewing   | live-validated form |
| Closing   | magnetic button that leans toward the cursor |

Plus a custom cursor that opens over anything interactive, and a hairline
scroll-progress bar. Cursor and hover-preview are gated to `pointer: fine` and
disabled under `prefers-reduced-motion`. Nothing is hover-only — every
interaction has a focus/keyboard path, and the plan was verified working on
both.

Earlier directions kept for comparison: `v1-brass.html` (brass on black) and
`v2-architectural.html` (elevation rail on bone paper).

## Run

```bash
cd azure-penthouse
python3 serve.py 8000        # then open http://127.0.0.1:8000/
```

**Use `serve.py`, not `python3 -m http.server`.** The stock module does not
implement HTTP Range requests — it answers every request with `200 OK` and the
whole file. A browser cannot seek a video served that way, so `video.seekable`
stays empty and the scrub does nothing. `serve.py` is the stock handler plus
`206 Partial Content` support. Verified: stock returns `200` for a
`Range: bytes=1000000-1100000` request; `serve.py` returns `206`.

Any range-capable static server works too (`npx serve`, nginx, Caddy,
GitHub Pages, Netlify).

## Files

```
index.html            the whole page — inline CSS + JS
serve.py              static server with Range support
media/scrub.mp4       1280w · 24fps · 720 frames · all-keyframe · 20 MB
media/scrub-mobile.mp4 720w · 24fps · 720 frames · all-keyframe · 7.4 MB
img/panel-1..6.webp   gallery slider panels, 1000x1500 (2:3)
img/poster.webp/.jpg  hero poster + closing-band background
```

## Gallery — synced card list

Left column is a list of six room cards; the right column is one large image
that swaps to match whichever card is active. The active card inverts to solid
white with near-black text (the palette's only inversion, which is why it reads
as emphasis without needing an accent colour).

Built as a real **tablist**, not a set of hover handlers:

- `role="tablist"` / `role="tab"` / `role="tabpanel"`, with `aria-selected`
  driving the inverted card state in CSS and `aria-labelledby` on the panel
  updating to the active tab.
- Roving `tabindex` — exactly one card is in the tab order at a time.
- Arrow keys move between rooms and wrap at both ends; Home/End jump to first
  and last. Verified: ArrowDown from card 6 wraps to 1, ArrowUp from card 1
  wraps to 6.
- Hover selects too, but only on `pointer: fine`. Hover is never the only way
  in — click and keyboard both work.
- All six images are in the DOM and cross-faded by class, so switching never
  shows a load flicker. Only the first is eager; the rest are `loading="lazy"`.

Card labels come from a `data-label` attribute rather than the heading text —
the titles contain `<br>`, so `textContent` returned "LivingRoom" with no
space.

On screens below 62rem the two columns stack **image first** (`order:-1`), so
the picture stays visible above the cards you are tapping.

## How the scrub works

1. A 600vh spacer holds a `position: sticky` video pinned at `top: 0`.
2. Scroll position across that spacer gives progress `0..1`.
3. `target = progress × duration`. A `requestAnimationFrame` loop eases the
   actual `currentTime` toward the target (lerp factor `0.12`), so it glides
   instead of snapping.
4. Every frame is a keyframe, so seeking to an arbitrary time is instant.

The preloader gates on `loadedmetadata` + `canplaythrough` before unlocking
scroll, with a 12-second ceiling and a `video error` fallback so a broken or
slow video can never trap the visitor.

## Regenerating the video

Sources: `~/Downloads/Villa Shots/Videos`, concatenated in this order —
`Fast_smooth_real_estate_walkthrough` → `Walkthrough_living_room_master_b…`
→ `Bedroom_to_games_room_walkthrough` (arrival → interiors → skyline).

```bash
ffmpeg -f concat -safe 0 -i list.txt -c copy joined.mp4

DL="delogo=x=1701:y=861:w=80:h=78"      # generator sparkle, see below

ffmpeg -i joined.mp4 -an -vf "$DL,scale=1280:-2,fps=30" -c:v libx264 -preset slow \
  -crf 20 -x264-params "keyint=1:min-keyint=1:scenecut=0" \
  -movflags +faststart scrub.mp4
ffmpeg -i joined.mp4 -an -vf "$DL,scale=720:-2,fps=24" -c:v libx264 -preset slow \
  -crf 27 -x264-params "keyint=1:min-keyint=1:scenecut=0" \
  -movflags +faststart scrub-mobile.mp4
ffmpeg -ss 27 -i joined.mp4 -frames:v 1 -vf "$DL,scale=1600:-2" \
  -c:v libwebp -quality 80 poster.webp
```

### Generator watermark

The source clips carry a four-pointed sparkle at x 1705–1777, y 865–935 in the
1920×1080 frame — same position in all three, static for the full duration.
`delogo` removes it by interpolating from the box border, applied *before*
the downscale so it works on original pixels.

The box is deliberately tight (4px margin on a 72×70 mark). `delogo`'s smear
scales with box area, so an 86×84 box left a visible soft patch on detailed
backgrounds — the water around t=25 — while 80×78 reduces it to a trace that
is not perceptible at delivered scale.

The still images (`gallery-*.webp`) were **not** watermarked at source and are
untouched. The poster is re-extracted from the de-watermarked chain.

The construction time-lapse (`Villa_construction_time-lapse_de…`) is
deliberately unused — a steel frame under construction contradicts a finished
42nd-floor residence. Same for the ground-level villa stills
(`Modern_villa_with_glass_walls`, `Building_plot_dusk`), which show pools and
palms rather than a tower.

## Room captions

Set in one array at the top of the script:

```js
var CAPTIONS = ["The Arrival","The Living Room","The Passage",
                "The Bedroom","The Games Room","The View"];
```

The brief specified *The Arrival / Living / The Kitchen / The Bedroom /
The Bath / The View*. The source footage contains no kitchen and no bathroom,
so the labels name what is actually on screen. Swap the array to restore the
original wording.

## The plan section

Six rooms, each filled with its own photograph, a darkening plate over it and a
visible border drawn on top. Hover / focus lifts the image to full colour,
fades the plate back and turns the border white.

Idle values matter more than they look: image `opacity` and the tint
**multiply**. The first attempt used `.34` opacity under a `.58` tint, leaving
only ~14% of the photo visible — the rooms still read as empty boxes. `.72`
under `.32` lands near 40%, which reads as a real image while staying clearly
the inactive state.

Labels are white with a dark `paint-order: stroke` halo, because once the tint
lifts on hover the bright parts of a photo (skyline, chandelier) would
otherwise swallow 11px text.

### Two layouts

Rooms render from the `PLAN_ROOMS` array rather than hand-written SVG, so the
geometry can change with the viewport:

| Layout | viewBox | Used |
|--------|---------|------|
| Wide   | `900x500`, 3+3 | ≥ 48rem |
| Tall   | `600x900`, 2x3 | < 48rem |

SVG text scales with the viewBox, so the wide plan on a 275px phone column
rendered its labels at **3.4px** and left rooms 55px tall — under any usable
tap target. The portrait layout gives 11px labels and 119x119px rooms at 320px.
A `matchMedia` listener re-renders and re-binds on crossing the breakpoint.

### Room naming

The asset set has **no kitchen, dining or bathroom photography** — only living
rooms, bedrooms and games rooms. Rather than put a living-room photo behind a
rectangle labelled KITCHEN, the placeholder rooms are named for the images that
exist. When the real plan and real room photography arrive, edit `PLAN_ROOMS`
and swap each `<rect>` for the architect's path.

## Footer image

Full-bleed band above the footer columns, cut 3:1 from the wide living-room
still (16:9 on narrow screens so it does not become a letterbox sliver). A
gradient dissolves it into the page background so the footer text sits on flat
ground rather than on photography.

```bash
ffmpeg -i SRC.jpeg -vf "crop=2752:917:0:260,scale=2000:-2"   -c:v libwebp -quality 80 footer.webp
```

## Verified

- No horizontal overflow at 320 / 360 / 390 / 414 / 768 / 834 / 1024 / 1280 /
  1440 / 1920 / 2560, plus landscape 740×360.
- Video covers the viewport at every one of those ratios.
- Contrast (WCAG AA, 4.5:1 floor), measured on rendered elements against
  their actual grounds: ink on paper 14.3:1, vermilion on paper 5.2:1, form
  labels 5.2:1, table headers 5.2:1, rail floor numbers 5.4:1, sheet titles
  5.9:1.
  Note: the muted-ink token started at `rgba(23,24,26,.45)` = **2.6:1** and
  failed outright — it carries form labels, table headers and the rail
  numbers. Raised to `.67`. Alpha-based muted tokens need checking against
  *every* ground they land on; `.64` passed on paper but gave only 4.47:1 on
  the sunken sheets.
- Form: rejects empty, short name, malformed email, short phone and past
  dates; accepts valid input and shows an in-page confirmation; reset works.
- All images have alt text; one `<h1>`; all inputs labelled; skip link present.
- Video attributes: muted, playsinline, preload=auto,
  disablepictureinpicture, no autoplay, no controls.

**Not verified here:** anything requiring the browser's frame pipeline — the
scrub *motion*, slider scrolling, and resize response. The in-app preview tab
runs backgrounded (`visibilityState: "hidden"`), which freezes that pipeline:

- `requestAnimationFrame` fired **1 frame in 7.6s** (vs ~460 expected) while
  `setInterval` ticked normally.
- A freshly attached `ResizeObserver` fired **0 times in 10.8s** — including
  the initial callback that always fires on `observe()`.
- `window.scrollTo` changes `scrollY` without dispatching scroll events, and
  `element.scrollLeft` will not set at all.
- `computer{screenshot}` times out.

Verified by other means instead: video seeking (`currentTime` set to 0 / 7.5 /
15 / 22.5 / 29.9 returned exactly those values), layout via
`getBoundingClientRect` across resized viewports, form logic via synthetic
events, and slider state on fresh load at each width (`sync()` runs
synchronously at wire-up, so load-path state is real).

Open the page in a real browser to confirm the feel of the scrub and slider.
