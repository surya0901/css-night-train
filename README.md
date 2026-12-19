# Night train

**[Live demo](https://surya0901.github.io/css-night-train/)**

A small animated scene built with nothing but HTML elements and CSS `@keyframes`. No images, no SVG, no JavaScript.

![A steam train crossing hills at night under a moon](docs/scene.png)

Open `index.html` in a browser. Hover the scene, or tab to it, to pause.

The [Codédex keyframes tutorial](https://www.codedex.io/projects/animate-images-with-keyframes-using-css) moves an image across the page with one animation. This scene runs 39 animations at once, and [`styles.css`](styles.css) is commented as a tour of the techniques that make that work.

## Techniques, and where to find them

**Only `transform` and `opacity` are animated.** Browsers can animate those two without redoing layout or repainting, so the scene stays smooth on a slow device. Moving things with `left` or `width` would force that work on every frame.

**Seamless scrolling.** Each hill layer is twice the scene's width and repeats its pattern exactly twice. Sliding it left by half its own width ends on a frame identical to the first, so the loop never jumps. Three layers move at different speeds (60, 28 and 7 seconds per loop) for parallax.

**Negative delays for staggering.** Twelve stars share one `twinkle` animation. Each has a different negative `animation-delay`, which starts it part way through its cycle. They are out of step from the first frame. A positive delay would have them all sit still and then start one by one.

**One animation, many elements, via custom properties.** The stars' positions and delays are set inline as `--x`, `--y` and `--d`. One rule reads them. No per-star CSS.

**`steps()` for things that should not be smooth.** The window lights flicker with `steps(1)`, which jumps between keyframes with nothing in between. An ease there looks like slow breathing, not a lamp.

**Long pauses inside a keyframe block.** The shooting star is invisible from 0 to 92 percent of its cycle and does all its moving in the last 8 percent. That gives a quick streak every 11 seconds with no script to schedule it.

**Speed tied to size.** The big driving wheel turns more slowly than the small ones. A larger wheel covers more ground per turn, so for the same train speed its rotation time scales with its diameter. The stylesheet computes it: `0.9s * 4.4 / 3`.

**Moving in a circle without rotating.** The coupling rod between the wheels uses `rotate() translateX() rotate()` with the second rotation cancelling the first, so it travels round the wheel while staying level.

**Spokes so rotation is visible.** A plain circle spinning looks identical to one standing still. The wheels are a conic gradient.

**Scales without media queries.** The scene is a size container and its children set `font-size: 1cqw`, so `1em` means one percent of the scene's width everywhere inside. Every measurement is in em.

**One global speed control.** Every duration is multiplied by `--speed`. Change it on `:root` to slow the whole scene.

## Accessibility

- With **reduced motion** turned on in the operating system, every animation is removed and the scene is a still picture.
- The scene can be **paused** by hover or keyboard focus, using one `animation-play-state` rule that every element inherits.
- It has a text description for screen readers.

## Browser support

Uses container query units (`cqw`) and `conic-gradient`, which are supported in current Chrome, Edge, Firefox and Safari. It was checked in Chrome only.
