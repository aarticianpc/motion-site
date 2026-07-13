# How this site is built — explainer (GSAP version)

A plain-language walkthrough of every technique in `index.html`, so you can explain it confidently on a call.

## The stack

- **HTML, CSS, and JavaScript**, one file, no build step.
- **GSAP + ScrollTrigger** (loaded from CDN) for all the motion. GSAP is the industry-standard animation library; ScrollTrigger is its plugin for tying animations to scroll.
- **Google Fonts** — "Space Grotesk" (headings), "Inter" (body).
- All visuals are **inline SVG**, so there are no image files to load — it stays fast.

Why this matters to the client: it's lightweight, fast, and built on GSAP — the same tool used for high-end animation/GSAP work — so the motion is smooth, controllable, and easy to extend.

## The one idea behind GSAP + ScrollTrigger

Everything is a GSAP **tween** (an animation from A to B) that either plays on its own or is attached to a **ScrollTrigger**. A ScrollTrigger has three things worth knowing:

- **trigger** — which element to watch.
- **start / end** — when it begins and finishes, written as "element position + viewport position" (e.g. `"top center"` = when the top of the element hits the center of the screen).
- **scrub** — if set, the animation is *tied directly to the scrollbar*, so scrolling up and down scrubs it forwards and back (like a video timeline). If not set, it just plays once when triggered.

That's the whole model. Every effect below is a tween + a ScrollTrigger with different settings.

## Section by section

**Hero** — Two blurred circles ("blobs") drift forever with looping GSAP tweens (`repeat:-1, yoyo:true`). The headline does a **line-mask reveal**: each line sits in a box with `overflow:hidden`, and GSAP animates the text up from `yPercent:110` with a stagger. As you scroll past, one scrubbed tween moves the whole hero up and fades it (`yPercent` + `opacity`). The marquee band and the scroll-cue line are also simple looping tweens.

**Statement (word-by-word)** — The sentence is split into individual words in JavaScript, then one GSAP tween animates their colour from grey to black with a `stagger`, attached to a **scrubbed** ScrollTrigger. Because it's scrubbed, the words light up as you scroll and un-light if you scroll back — the classic "reading" effect.

**Solutions (stacked expanding rows)** — Each row has its own ScrollTrigger with `start:"top center"` and `end:"bottom center"`. When a row straddles the center line it becomes "active"; JavaScript toggles an `active` class, and **CSS transitions** handle the smooth expand (`max-height`) and the **diagonal image reveal** (a `clip-path` polygon that grows from a slanted edge). You can also click a row to open it. (GSAP decides *when*; CSS does the *smoothing* — a clean split.)

**Video** — A standard `<video>` (autoplay, muted, loop — muted is required for autoplay). A scrubbed GSAP tween shifts it vertically for a subtle **parallax** as you scroll past, and a dark overlay keeps the caption readable. *(The clip is a placeholder — swap in real footage.)*

**Diagonal reveal ("Replicating the model")** — A coloured **cover** panel sits over the image, skewed with `skewX(-9deg)`. A scrubbed tween slides the cover away (`xPercent`), and because it's skewed, its trailing edge uncovers the image on a **diagonal** as you scroll.

**Projects (horizontal scroll)** — The canonical GSAP move: ScrollTrigger **pins** the section in place, and while it's pinned a scrubbed tween moves the card track sideways (`x`), so the cards scroll **horizontally while you scroll down**. `invalidateOnRefresh` recalculates the distance on resize.

**CTA button (magnetic)** — Uses `gsap.quickTo` — a high-performance GSAP helper — to smoothly pull the button toward the cursor on mouse-move and spring it back on leave.

## Performance & accessibility (good to mention)

- GSAP animates GPU-friendly properties (`transform`, `opacity`), so it stays smooth; `will-change` hints help.
- **`gsap.matchMedia("(prefers-reduced-motion: no-preference)")`** wraps all the motion — if a user has "reduce motion" on in their OS, none of it runs and content still shows. (Accessibility point clients like.)
- `ScrollTrigger.refresh()` runs on load so positions are correct after fonts settle.
- Fully responsive — layouts collapse to single-column on mobile.

## One-paragraph version to say to the client

"It's built with GSAP and ScrollTrigger. The model is simple: every effect is a GSAP tween attached to a ScrollTrigger, and I control it with start/end positions and scrub. Scrubbed triggers tie an animation directly to the scrollbar — that's how the word-by-word text, the diagonal wipe, the video parallax, and the horizontal project scroll work. The stacked sections use a trigger at screen-center to drive the active state, with CSS handling the smooth expand. The horizontal gallery uses ScrollTrigger's pinning. I animate only GPU-friendly properties, use gsap.matchMedia to fully respect reduced-motion, and refresh ScrollTrigger on load — so it performs well and stays accessible. It's all clean and easy to extend or drop into a Webflow or Shopify build."
