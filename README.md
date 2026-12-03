# ASER AI — Unified Website Project

## Shared architecture
Every page loads the same two stylesheets and the same JavaScript file.

```text
aser-ai/
├── index.html
├── platform.html
├── style/
│   ├── main.css
│   └── responsive.css
├── script/
│   └── main.js
└── assets/
    └── images/
```

## Typography
- **Headings:** Space Grotesk — geometric, modern, technical and suited to an AI platform.
- **Body/UI:** Inter — highly readable for paragraphs, navigation, labels and interface copy.
- Fonts load from Google Fonts. System fallbacks are included in CSS.

## CSS responsibility
- `style/main.css`: shared design tokens, colours, header/footer, buttons, cards, page sections and all base styling for every page.
- `style/responsive.css`: shared tablet/mobile/large-screen media queries extracted from the original stylesheet and kept in their original order.

There is no separate CSS file per page. Unique section styling remains in the single shared `main.css` and is scoped with section-specific class names.

## JavaScript
`script/main.js` contains the shared, null-safe vanilla JS for homepage parallax, Pantheon parallax, scroll reveals, card pointer lighting and in-page navigation.

## Run
Open the project folder in VS Code and run `index.html` with Live Server. `platform.html` uses the same shared CSS and JS.

## Source coverage
The provided ZIP included `index.html`, `platform.html`, the original main stylesheet, the original script, and `homeHerosection.png`. Links to other pages are retained, but their HTML files were not included in the supplied ZIP.

## Contact form (FormSubmit)
`contact.html` sends submissions through FormSubmit (https://formsubmit.co), which emails them
to the address at the end of the form's `data-endpoint`:

```html
data-endpoint="https://formsubmit.co/ajax/info@aser.ai"
```

- To send to a different inbox, change only the email in that URL.
- The **first** submission to a new email triggers an "Activate Form" email from FormSubmit.
  Click it once; that first test message is not delivered, every message after it is.
- Emails arrive as a table (name, email, company, topic, message, page). Hit Reply to answer the visitor.
- A hidden honeypot field drops bot submissions.

## Clean URLs (Dec 2026)
- Links no longer use `.html`: the home page is `/`, other pages are `/platform`, `/contact`, etc.
- The Research & Development page is now `emerging-use-cases.html`, served at `/emerging-use-cases`.
- `.htaccess` (website root) serves `/page` from `page.html` and 301-redirects old URLs:
  `/index.html` → `/`, `/page.html` → `/page`, `/research-development(.html)` → `/emerging-use-cases`.
- Local preview: VS Code Live Server does not resolve extensionless links. Preview with a server
  that supports them, e.g. `npx serve .` (which also handles clean URLs).

### If the host runs nginx instead of Apache
```nginx
location = /index.html { return 301 /; }
location ~ ^/research-development(\.html)?/?$ { return 301 /emerging-use-cases; }
location ~ ^/(.+)\.html$ { return 301 /$1; }
location / { try_files $uri $uri.html $uri/ =404; }
```

### Vercel (GitHub → Vercel)
Vercel ignores `.htaccess`; it uses `vercel.json` instead (already included):
`cleanUrls` serves `/page` from `page.html` and redirects `/page.html` → `/page` and `/index.html` → `/`;
`trailingSlash: false` removes the trailing slash; `redirects` sends `/research-development` → `/emerging-use-cases`.
In Vercel project settings: Framework Preset = Other, no build command, output directory = root.
