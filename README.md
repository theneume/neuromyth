# Neuromythology

The site for Leo Kendrick's Neuromythology — the science of self and the architecture of human conflict.

Static HTML, CSS and a little vanilla JavaScript. No build step, no dependencies.

## Pages

- `index.html` — the main site: the four types, the eight archetypes, cultural avatars, the free book, the books, and a contact form.
- `missing_piece.html` — the free book, with the archetype calculator.

## Assets

- `style.css` — the main site stylesheet (parchment, ink, type, layout).
- `missing_piece_style.css` — the book page stylesheet.
- `images/` — the world tree, the four type symbols (moon, rose, eagle, lion) and the eight archetype portraits.
- `celeb_photos/` — the cultural avatar photographs.
- Book covers and the author photograph sit at the root.

## Running locally

```
python3 -m http.server 8765
```

Then open `http://localhost:8765`.
