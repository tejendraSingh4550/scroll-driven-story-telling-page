# Auralis One — Product Story

A responsive, single-page product biography for Auralis One, told as an editorial scroll-driven story. The headphone illustrations and scene artwork are built into the page with SVG and CSS; no build step or JavaScript is required.

## Run it

Open `index.html` in a modern browser. For a local server, run:

```sh
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## What’s inside

- CSS scroll progress and hero parallax using `animation-timeline: scroll()`.
- Section reveals and artwork motion using `animation-timeline: view()`.
- Responsive layouts, reduced-motion handling, and readable static content when scroll-driven animations are unsupported.
- Custom inline SVG product illustrations and CSS-built scenes.

The page loads Manrope and DM Mono from Google Fonts. If those fonts are unavailable, local system fonts are used instead.
