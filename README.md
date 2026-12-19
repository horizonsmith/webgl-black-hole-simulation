# WebGL Black Hole Simulation

A single-file, zero-dependency **WebGL / GLSL** simulation of a spinning, Kerr-inspired black hole: gravitational lensing, a Doppler-beamed accretion disk, and a razor-thin photon ring, rendered in real time in a fragment shader.

![WebGL black hole simulation preview](preview.png)

## Live Demo

👉 **https://horizonsmith.github.io/webgl-black-hole-simulation/**

## Key Features

- Ray-marched light bending around the event horizon (fragment shader, up to 110 steps per pixel)
- Rotating accretion disk with relativistic Doppler beaming and redshift
- Photon ring hugging the shadow boundary
- Procedural twinkling starfield (no textures, no network requests)
- Mouse parallax and scroll-based zoom
- Respects `prefers-reduced-motion` (frozen animation, throttled to about 20 FPS)
- Pauses rendering when the tab is hidden or the canvas is off-screen
- One HTML file, no build step, no external libraries

> **Note:** This is a visual, physically *inspired* approximation, not a full Kerr-metric geodesic integrator.

## Browser / WebGL Requirements

- Any modern browser with **WebGL 1.0** (Chrome, Edge, Firefox, Safari, mobile browsers)
- GPU/driver support for `highp float` in fragment shaders
- A dedicated or modern integrated GPU is recommended for smooth full-screen rendering

If WebGL is unavailable, the canvas stays blank (dark background).

## How to Run Locally

Download `index.html` (or use **Code → Download ZIP** and extract it), then double-click `index.html` to open it in your browser.

Or serve it locally:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## How to Embed in WordPress

**Option A: Custom HTML block (simplest)**

Add a *Custom HTML* block and paste:

```html
<div style="position:relative;width:100%;height:100vh;min-height:660px;">
  <iframe src="https://horizonsmith.github.io/webgl-black-hole-simulation/"
          title="WebGL black hole simulation" loading="lazy"
          style="position:absolute;inset:0;width:100%;height:100%;border:0;"></iframe>
</div>
```

**Option B: Reusable shortcode**

Step 1: In **Code Snippets**, click **Add New**.

Step 2: Paste this code, set it to **Run snippet everywhere**, and save:

```php
add_shortcode( 'black_hole', function () {
    $src = esc_url( 'https://horizonsmith.github.io/webgl-black-hole-simulation/' );
    return '<div style="position:relative;width:100%;height:100vh;min-height:660px;">'
         . '<iframe src="' . $src . '" title="WebGL black hole simulation" loading="lazy" '
         . 'style="position:absolute;inset:0;width:100%;height:100%;border:0;"></iframe></div>';
} );
```

Use it with `[black_hole]` in any page or block.

**Inline into a theme (advanced):** copy the `<canvas>`, `<style>` and `<script>` into your template. The script looks up the IDs `home` and `bhCanvas`, so rename them if your theme already uses either. Scroll-zoom works only when inlined, not inside an iframe.

## Security & Customization Notes

- The file makes **no network requests**, uses **no cookies/storage**, and contains no keys or tokens.
- Review the code before embedding third-party HTML in a live site. Prefer the iframe method, which sandboxes the script from your theme.
- Tweak the look in the GLSL block:
  - `RIN` / `ROUT`: inner and outer disk radius
  - `MAX_STEPS`: quality vs. performance
  - `omega` and the `phase` line: disk rotation speed and direction
  - `uv *= 1.0 - 0.16 * uScroll`: scroll-zoom strength
- For low-end devices, lower `MAX_STEPS` (for example, 70).

## Inspiration & References

- Visual concepts inspired by James, von Tunzelmann, Franklin & Thorne (2015), *Gravitational lensing by spinning black holes in astrophysics, and in the movie Interstellar*, Classical and Quantum Gravity 32, 065001 ([arXiv:1502.03808](https://arxiv.org/abs/1502.03808)).
- This is an original, zero-dependency, real-time GLSL visual approximation, not a full Kerr geodesic or ray-bundle solver.

## License

Released under the [MIT License](LICENSE). Copyright © 2026 Rajkumar ([@horizonsmith](https://github.com/horizonsmith)).

If you use or fork this project, please keep the license notice and credit the original author.
