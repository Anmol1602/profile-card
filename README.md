# Anmol Varshney | Profile Card

A responsive personal profile card for Anmol Varshney, a software development engineer focused on backend systems and applied AI. The card highlights work with distributed systems, generative AI and RAG, and C++ algorithms.

## Open the card

Download [index.html](https://raw.githubusercontent.com/Anmol1602/profile-card/main/index.html) and double-click the saved file to open it in a modern browser. If the link shows source code, use **Save page as** to save it as `index.html`.

The HTML file includes the CSS, JavaScript, portrait, and SVG artwork. It works offline without a build step or dependencies. Visiting GitHub or LinkedIn requires an internet connection.

## Features

- **Light and dark themes** follow your system preference until you use the theme button. The browser remembers your choice when local storage is available.
- **Save contact** generates `Anmol-Varshney.vcf` in the browser with the name, role, email, and both social links. Open the downloaded file to import it into a contacts app.
- **Responsive layout** adapts to small phones and wide screens. Keyboard focus indicators, accessible button labels, and reduced-motion support are built in.

## Customize the card

Edit [index.html](./index.html) and refresh the browser to see changes.

| To change | Where to edit |
| --- | --- |
| Name, role, bio, and skills | The header and technical skills section inside `<main>` |
| Profile photo | The JPEG data URL in `img.avatar` |
| Theme colors | CSS variables in `:root` and `:root[data-theme="dark"]` |
| Contact details | The social links and both the visible email address and its `mailto:` link |

The vCard reads the displayed name, role, email, and social links from the page. If you change the name, also update the structured `N` field and download filename in the save handler, the portrait's alt text, and the page metadata.
