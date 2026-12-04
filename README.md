# Draw

A simple drawing app for little hands. Pick Sparkly or Colouring, tap a colour, then draw.

Address once published: **https://conngrok.github.io/draw/**

This is a public page with no password and no tracking. It is a separate GitHub repo (`conngrok/draw`), so it will not touch The Fife Gazette or its password lock. It costs nothing to run.

## How to use it

- Tap a colour, then draw with a finger or the mouse. Lines glow, like a neon pen.
- The three dots pick a thin, medium or thick line.
- The rubber is the eraser.
- When a picture is finished, tap the green tick. You can **Save** it into the gallery on this device, or **Delete** it (hold the bin, or tap it twice) to start a new blank page.
- The grid button opens the saved pictures. Tap one to see it big. You can delete it from there (it asks you to confirm), and there is a smaller download button if you want a copy.
- Pictures are stored only on that phone, tablet or computer, not on the internet.
- On a phone or tablet you can use **Add to Home Screen** for a full-screen app with its own icon. After the first visit it also works offline.

## Publishing

Nothing is live until Connor says so. When he does, from this folder run:

```
python3 scripts/publish_draw.py
```

That creates the public `conngrok/draw` repo if needed, uploads only the site files, turns on GitHub Pages, and checks the live address. It reads the GitHub token from `~/.config/conngrok/gh_token` and never prints it.
