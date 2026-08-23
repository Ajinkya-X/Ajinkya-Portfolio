# Ajinkaya Pratap Bhosale — Portfolio

Personal portfolio of a final-year B.Tech Computer Science student working toward
a Java full stack role. Core and Advanced Java, OOP, JDBC and MySQL underneath;
JavaScript, HTML, CSS and Bootstrap on top.

**Live site:** https://ajinkya-x.github.io/Ajinkya-Portfolio/

## The idea

The page is built as a dive. Scroll position is converted into a `--depth`
custom property on the root element, and everything downstream reads from it —
the water darkens, the sea life changes, and a gauge reports the real
oceanographic zone you are passing through: sunlight, twilight, midnight, abyss,
hadal. One scroll handler, one source of truth.

## Stack

No framework and no build step. Three files served as-is:

| File | What it holds |
| --- | --- |
| `index.html` | Markup and inline SVG icons |
| `styles.css` | Three-layer design tokens, components, responsive ladder |
| `script.js` | Depth engine, nav, reveals, modal, form, tag cloud |

The only external dependencies are Google Fonts (Sora, Space Grotesk,
Unbounded) and Three.js from a CDN for the hero particle field. If Three.js
fails to load the CSS water layers still carry the hero, so it degrades rather
than breaks. `prefers-reduced-motion` and `prefers-color-scheme` are both
respected, and a `<noscript>` block reveals all content if JavaScript is off.

## Running it

```bash
git clone https://github.com/Ajinkya-X/Ajinkya-Portfolio.git
cd Ajinkya-Portfolio
python -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` directly from the file
system also works; a server is only tidier.

## Deploying

GitHub Pages, from the repository root:

1. Settings → Pages
2. Source: *Deploy from a branch*
3. Branch: `main`, folder `/ (root)`

## A note on the contact form

The site is static, so there is no server to receive a submission. The form
validates its fields and then hands the composed message to the visitor's own
email client via `mailto:`. The UI says so. To collect messages properly the
form would need a third-party endpoint such as Formspree or a Cloudflare
Worker; nothing in the current code pretends to have one.

## Structure

```
index.html
styles.css
script.js
assets/     resume PDF
images/     portrait
AUDIT.md    self-review notes
```

## Contact

- Email: ajinkaya01@gmail.com
- GitHub: https://github.com/Ajinkya-X
- LinkedIn: https://linkedin.com/in/ajinkaya
