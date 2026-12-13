# Landing Page Template

A clean, responsive landing page for a SaaS product, built with plain HTML and CSS -
no frameworks, no build step. Open `index.html` in a browser and it works.

The product shown, **Teamtide**, is fictional and used only as example content.

## Sections

- **Header** - sticky navigation with a mobile menu
- **Hero** - headline, call-to-action buttons and a CSS-only product mock-up
- **Features** - six feature cards with inline SVG icons
- **Pricing** - three plans with a highlighted "most popular" tier
- **Testimonials** - three clearly marked placeholder quotes, ready to replace
- **FAQ** - accessible accordion using native `<details>` elements
- **Contact form** - client-side validation and a thank-you message (no backend)
- **Footer**

## Highlights

- Responsive from 375px phones to wide desktops, with no horizontal scrolling
- Automatic light and dark themes via `prefers-color-scheme`
- Accessible: semantic HTML, skip link, labelled form fields, visible focus styles,
  keyboard-friendly menu and FAQ, `prefers-reduced-motion` support
- Lightweight: two files, about 30 lines of inline JavaScript, Google Fonts (Inter) as
  the only external resource, with a system-font fallback
- Easy to re-brand: colours, radius, width and font are CSS custom properties

## Getting started

```bash
# Option 1: just open the file
start index.html        # Windows
open index.html         # macOS

# Option 2: serve it locally
python -m http.server 8000
# then visit http://localhost:8000
```

To publish, upload `index.html` and `style.css` to any static host
(GitHub Pages, Netlify, Cloudflare Pages, shared hosting, ...).

## Customising

**Brand colours and fonts** - edit the variables at the top of `style.css`:

```css
:root {
  --brand: #2f6bff;      /* buttons, links, highlights */
  --accent: #14b8a6;     /* secondary highlight */
  --radius: 14px;        /* card corner radius */
  --container: 1120px;   /* max content width */
  --font: "Inter", system-ui, sans-serif;
}
```

The dark theme has its own set of values inside `@media (prefers-color-scheme: dark)`.
To use a different Google Font, replace the `<link>` in `index.html` and update `--font`.

**Content** - all text lives in `index.html`, one commented block per section.
Replace the product name, copy, plan prices and FAQ entries directly.

**Testimonials** - the quotes are placeholders. Replace them with real customer quotes
(with permission) and remove the placeholder note above them.

**Contact form** - the form currently shows a thank-you message without sending data.
To receive messages, point the form at a form service or your own endpoint:

```html
<form class="contact-form" id="contact-form" action="https://your-endpoint" method="POST">
```

and remove `e.preventDefault()` from the submit handler (or send the data with `fetch`
before showing the thank-you message).

## Project structure

```
landing-page-template/
├── index.html   # markup and a small inline script (menu + form)
├── style.css    # all styles, theme variables at the top
└── LICENSE
```

## License

MIT - see [LICENSE](LICENSE).

---

Need something similar? I take freelance work.
