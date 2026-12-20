# Plus One Cards

Single static page (`index.html`), no build step. Hosted on GitHub Pages.

- 50 tarot-style prompt cards (`const C=[...]` in the script). Swipe, draw at random, flip to reveal.
- Opened cards are remembered per device in localStorage (`p1-local`); Reset clears them.
- Password gate: SHA-256 of the lowercased password is in `const H`. It only hides the page from casual visitors; it is not real security.
- Sounds are generated with the Web Audio API (no audio files).
