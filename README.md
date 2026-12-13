# Personal website

Static personal website (plain HTML + CSS, no build step), based on the
LaTeX CV in `../Academic-CV/main.tex`.

## Files

- `index.html`: all content
- `style.css`: styling (neutral purple, supports dark mode)
- `photo.jpg`: circular profile photo (square crop)

## Preview locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

Hosted on GitHub Pages at https://martaknezevic.github.io. Push to `main` to update.

When the CV changes, update `index.html` to match.
