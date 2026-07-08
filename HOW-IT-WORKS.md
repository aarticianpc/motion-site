# How this site is built — explainer

A plain-language walkthrough of every technique in `index.html`, so you can explain it confidently.

## The stack (what it's made of)

- **Plain HTML, CSS, and vanilla JavaScript.** One file, no build step.
- **No frameworks, no animation libraries** (no React, no GSAP, no jQuery). Every animation is hand-written.
- **Google Fonts** — "Space Grotesk" (headings) and "Inter" (body).
- **All visuals are inline SVG** (the blueprint drawings), so there are no image files to load — it stays fast and portable.

Why this matters to the client: it's lightweight, loads fast, scores well on Core Web Vitals, and has no dependencies to break or update. It can drop into any stack later (including being rebuilt in Astro, Next.js, Webflow, or a design tool).

## The two core ideas behind all the motion

Almost everything is one of these two patterns. If you understand these two, you understand the whole site.

**1. IntersectionObserver — "do something once when an element enters the screen."**
The browser watches an element and tells us the moment it scrolls into view. We use it for:
- Headline reveals (the text slides up once when its section appears).
- The stacked Solutions rows (which row is currently in the center of the screen becomes the "active" one).

It's efficient because the browser does the watching for us — we're not constantly measuring.

**2. Scroll-linked animation with requestAnimationFrame — "tie an animation directly to the scroll position."**
For effects that move *continuously as you scroll* (not just once), we run a single loop:
- One scroll listener records how far the page is scrolled.
- `requestAnimationFrame` runs an `update()` function once per frame (max ~60fps), so it's smooth and never lags the page.
- Inside `update()`, we measure where a section is on screen and turn that into a number from 0 to 1 (its "progress"), then map that progress onto a CSS value.

We use this for: the word-by-word statement, the hero parallax, the diagonal image wipe, the video parallax, and the horizontal projects scroll.

Everything else (hover states, the row opening) is just **CSS transitions** — JavaScript flips a class, and CSS animates the change smoothly.

## Section-by-section

**Hero** — An animated gradient background made of two blurred coloured circles ("blobs") that drift with a CSS keyframe animation. The headline uses a **line-mask reveal**: each line sits inside a box with `overflow:hidden`, and the text starts pushed down and slides up into view. As you scroll away, the whole hero block gently moves up and fades (scroll-linked parallax).

**Statement (word-by-word highlight)** — The sentence is split into individual words in JavaScript. As the section scrolls through the screen we calculate its progress (0→1) and light up the words one by one from grey to black. This is the "reading" effect you see on high-end sites.

**Solutions (stacked expanding rows)** — Four thin rows. An IntersectionObserver with a narrow band in the **center of the screen** decides which row is active; that row expands (a CSS `max-height` transition) and its image **wipes in diagonally** using `clip-path` (a polygon shape that grows from a slanted edge to the full rectangle). The +/– icon and label are pure CSS transitions. You can also click a row to open it.

**Video** — A standard HTML `<video>` set to autoplay, muted, and loop (muted is required for autoplay to work in browsers). A dark gradient overlay sits on top so the caption stays readable, and the video gets a subtle parallax as you scroll past. *(The current clip is a placeholder — swap in real footage.)*

**Diagonal reveal ("Replicating the model")** — The image is revealed by a `clip-path` that is **driven by scroll position**: as the section moves up the page, the diagonal edge sweeps across and uncovers the image. Different from the Solutions wipe (which fires once when active) — this one is tied continuously to scroll.

**Projects (horizontal scroll)** — The section is made tall (320% of the screen) and the visible part is "pinned" with `position:sticky`. As you scroll down through that tall area, we convert the scroll progress into a sideways `translateX`, so the cards move **left while you scroll down**. A classic "vertical scroll drives horizontal movement" effect.

**CTA button (magnetic)** — On mouse-move over the button, we measure the cursor's distance from the button's center and nudge the button toward it, so it feels like it's attracted to the cursor. It springs back on mouse-leave.

**Marquee** — The looping text band at the bottom of the hero is 100% CSS (a duplicated strip translated left forever).

**Progress bar** — The thin coral bar at the very top fills based on how far down the page you are.

## Performance & accessibility (good things to mention)

- We only animate `transform`, `opacity`, and `clip-path` — the properties browsers can animate on the GPU — so it stays smooth.
- The scroll listener is **passive** and throttled through `requestAnimationFrame`, so scrolling never janks.
- `will-change` hints tell the browser what's about to move.
- **`prefers-reduced-motion`** is respected — if a user has "reduce motion" turned on in their OS, all animation is switched off and content still shows. (Accessibility point clients like to hear.)
- Fully responsive — layouts collapse to single-column on mobile.

## One-paragraph version to say to the client

"It's built with clean, dependency-free HTML, CSS and JavaScript — no heavy frameworks, so it's fast and portable. The motion comes from two techniques: the browser's IntersectionObserver, which triggers reveals as elements enter the screen, and a scroll-linked animation loop running on requestAnimationFrame, which ties effects like the word-by-word text, the diagonal image wipes, and the horizontal project scroll directly to your scroll position. All the smooth hover and expand states are CSS transitions. I only animate GPU-friendly properties and I respect reduced-motion, so it performs well and stays accessible. The whole system is component-like and easy to extend or rebuild in Astro, Next, or a visual tool later."
