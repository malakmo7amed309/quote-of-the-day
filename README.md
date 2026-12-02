# Quote of the Day

One quote a day, picked by the date so everyone sees the same one. Shuffle for another, copy it for a status, and it runs offline with no build step.

**Live demo:** https://malakmo7amed309.github.io/quote-of-the-day/

![Screenshot](docs/screenshot.png)

## What it does

- One quote a day, picked by the date, so it is the same for everyone all day
- **New quote** (or the spacebar) shuffles to another one
- **Copy** puts the quote and its author on your clipboard for a status or a message
- Every quote carries its author

## Stack

- HTML5
- CSS3 (custom, no framework)
- Vanilla JavaScript

## Standout detail

The quote of the day is deterministic: a date-seeded index picks it, so there is no random jump on every reload - it changes once a day, like a real quote-a-day calendar.

## Run it locally

It is a static site - open `index.html`, or serve the folder:

```bash
python3 -m http.server
```

GitHub Pages serves the copy in `docs/`.
