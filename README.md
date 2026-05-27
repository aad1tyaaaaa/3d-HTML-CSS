# 3D Banner (CSS Only)

A small front-end project that creates a 3D rotating “image carousel” effect using pure CSS transforms and a decorative background.

## Files
- `index.html` – Page markup + inline CSS for the background
- `style.css` – Main styling for the 3D slider + layout
- `dragon_*.jpg` – Images used in the rotating 3D slider
- `bg.jpg` / `bg.png` – Background image used behind the slider
- `model.png` – Decorative “model” image layer

## How it works
- The rotating 3D effect is achieved with:
  - `.slider` using `transform: perspective(...) rotateX(...) rotateY(...)`
  - Each `.item` is rotated around the Y-axis using `transform: rotateY(...) translateZ(...)`
- The background is added using `body::before`.

## Run
Just open `index.html` in a browser.

## AI prompt to generate something like this + README
Copy/paste the prompt below when using an AI code generator:

```text
Create a simple single-page HTML/CSS project that shows a full-screen (100vh) banner.
It must include:
1) A CSS-only 3D rotating carousel of 10 images arranged around the Y-axis (no JS).
   Use perspective and translateZ, and animate rotation with keyframes.
2) A decorative background layer using a ::before pseudo-element on the body
   that uses a local background image (e.g. bg.jpg).
3) A large outlined headline using data-content with -webkit-text-stroke.
4) A small author text block.
5) A separate `style.css` file for all main styles and an inline <style> only if needed.

Output:
- `index.html`
- `style.css`
- include a `README.md` that explains the structure and how it works.
Also assume that the image assets are already present locally:
- dragon_1.jpg ... dragon_10.jpg
- bg.jpg
- model.png

Make it responsive with at least 2 media queries (tablet and mobile).
```

## Notes
If you add a new background image, update the URL in `index.html` where `body::before` sets `background-image`.

