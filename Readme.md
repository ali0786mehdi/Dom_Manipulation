# DOM events and browser storage

Open [index.html](index.html). Type a name and press Enter, switch themes and choose a colour with the keyboard or mouse.

- Reload the page. The greeting, theme and counters should return. The timer, activity log and individual tile colours start fresh.
- Inspect the grid listener. All eight buttons share one click handler, which reads the selected colour from `dataset` and dispatches a `boxClicked` event.
- Press Reset to clear the four stored values used by this page. Other local storage entries should survive.

The name stays in this browser. This is a greeting exercise with no account system.
