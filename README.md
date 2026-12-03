# Draw

A simple drawing page for little hands. Tap a colour, then draw.

Address once published: **https://conngrok.github.io/draw/**

This is a public page with no password and no tracking. It is a separate GitHub repo (`conngrok/draw`), so it will not touch The Fife Gazette or its password lock.

## How to use it

- Tap a colour, then draw with a finger or the mouse.
- The three dots pick a thin, medium or thick brush.
- The rubber is the eraser.
- The bin clears the page, but only if you hold it down or tap it twice, so it is hard to wipe by accident.
- The small arrow in the corner saves a picture (meant for a grown-up).
- On a phone or tablet you can use **Add to Home Screen** for a full-screen app with its own icon. After the first visit it also works offline.

## Publishing

Nothing is live until Connor says so. When he does, from this folder run:

```
python3 scripts/publish_draw.py
```

That creates the public `conngrok/draw` repo if needed, uploads only the site files, turns on GitHub Pages, and checks the live address. It reads the GitHub token from `~/.config/conngrok/gh_token` and never prints it.
