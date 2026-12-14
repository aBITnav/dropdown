# Transparent CSS Dropdown Menu

A lightweight HTML/CSS navigation bar with translucent dropdown menus and hover/focus states—no JavaScript required for the core menu component.

## Files

- `index.html` — Root entry point (ready for GitHub Pages) mirroring the transparent dropdown menu demo with a link to the Material Design demo.
- `drop down/index.htm` — Original transparent dropdown menu HTML page.
- `drop down/styles.css` — Pure CSS styling for the horizontal menu bar, translucent dark items (`opacity: .8`), hover/focus highlight states, and nested dropdown reveal (`li:hover li`, `li:focus-within li`) over a CSS `linear-gradient` background.
- `assets/dropdowns.html` — Standalone demo page showcasing 30 Material Web (`@material/web`) `<md-outlined-select>` dropdowns.

## Local Preview

Clone the repository and either open `index.html` directly in a browser or serve the directory locally:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000/](http://localhost:8000/) in your browser.

## License

This project is licensed under the [MIT License](LICENSE).
