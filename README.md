# Accessible Accordions

A small accordion component built with plain HTML, CSS and JavaScript, designed to be usable with a keyboard and a screen reader.

## Features

- Each section header is a real `<button>`, so it can be focused and activated like any other control.
- `aria-expanded` tells assistive technology whether a section is open or closed.
- `aria-controls` links each button to its content, and each content panel is a `region` labelled by its button.
- Keyboard support:
  - `Enter` or `Space` opens and closes the focused section.
  - `Arrow Down` moves focus to the next section header.
  - `Arrow Up` moves focus to the previous section header.

## Files

| File | Purpose |
|---|---|
| `index.html` | Page markup with three example accordion sections |
| `accordion.css` | Styling for the accordion |
| `accordion.js` | Open/close behaviour and keyboard handling |

## Run it

No build step is needed. Download or clone the repo and open `index.html` in a browser.
