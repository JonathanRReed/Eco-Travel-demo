# Nomadiq Travel Destinations

A travel-site demo for the UT Dallas Global Career Accelerator, in partnership with Podium Education. Built with HTML, CSS, and JavaScript to practice responsive layouts, theme controls, and accessible forms.

The destinations are sample content. The contact form validates fields in the browser; it does not send messages or book trips.

## Preview

Open `index.html`. There is no build step. Images load from external URLs, so they need a network connection.

| File | Contents |
| --- | --- |
| `index.html` | Page markup and SVG icons |
| `styles.css` | Layout, colors, typography, and themes |
| `script.js` | Navigation, theme selection, scrolling, and form validation |
| `Assets/Favicon.png` | Browser and touch icon |

## Controls and customization

The theme toggle follows the system preference until a visitor chooses a theme. That choice persists in browser storage. The mobile menu closes after a link click or Escape. Focus indicators, form status messages, and reduced-motion handling support keyboard and screen-reader use.

Change `--hero-image` in `styles.css` to replace the hero image. Edit variables in `:root` and `html[data-theme="dark"]` for colors. Add SVG symbols in `index.html` and reference them with `<use href="#icon-id">`.

## Credits and use

[UT Dallas Global Career Accelerator](https://www.podium.utdallas.edu/). Demo images are from Unsplash.

This is an educational, noncommercial student project. Reuse for learning with attribution. Replace images and text before public or commercial deployment, and check the rights and availability of external assets.
