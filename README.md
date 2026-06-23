# Ripplet — Landing Page

An ultra-minimalist, single-screen cinematic landing page whose only purpose is to
set a mood and drive app downloads.

## Run it

It's a single self-contained file. Just open `index.html` in a browser, or serve the
folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Structure

- `index.html` — the entire page (HTML + Tailwind CSS via CDN). One fixed viewport, no scroll.
- `assets/background.jpg` — the fixed, full-screen background photograph.
- `assets/logo.png` — the white, transparent Ripplet wordmark shown at the top.

## Design notes

- **Background:** fixed, full-screen photo (`object-cover`, `h-screen`, `w-screen`, `bg-center`).
- **Top:** nothing but the Ripplet logo, centered and minimal.
- **Center:** dead-center headline + subheading. Headline is massive, crisp, pure white
  with tight tracking; subheading uses `text-white/60` for a moody hierarchy.
- **Bottom-middle:** the "Get the App" CTA, a flat **matte-glass** button
  (`backdrop-blur-md`, `bg-white/10`, `border-white/20`) — deliberately no glow,
  shadow, or glossy gradient.

## Swapping in the original brand assets

The images in `assets/` are high-fidelity recreations so the page renders perfectly
out of the box. To use the original photograph and logo, replace the files in place
(keeping the same filenames), or update the two `src` paths in `index.html`:

```html
<img src="assets/background.jpg" ... />   <!-- background photo -->
<img src="assets/logo.png" ... />          <!-- Ripplet logo (white, transparent PNG) -->
```

For the best result the logo should be a white wordmark on a transparent background.
