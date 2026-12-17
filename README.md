# Joyce Dias — Portfolio Website

A single-page portfolio for project management and project administration roles.

**Live site:** https://joy-dias.github.io

Plain HTML, CSS and a little JavaScript: no build step, no frameworks, free to host on GitHub Pages.

**Design:** autumn palette (linen, rust, amber, moss), Scandinavian whitespace and restraint,
and a zen ensō motif. Fonts: Fraunces (headings) and Inter (body) from Google Fonts.

## Structure

```
index.html            All page content: hero, about, strengths, selected work, journey, experience, education, contact
css/styles.css        All styling; colors and fonts are variables at the top
js/main.js            Mobile menu, scroll fade-ins, number count-up, active nav link
assets/img/joy.jpg    Headshot
assets/img/favicon.svg
.nojekyll             Tells GitHub Pages to serve files as-is
```

Private source files are kept locally and excluded from git by `.gitignore`.

## Editing

- **Text:** edit `index.html`. Each section starts with a comment like `<!-- ============ ABOUT ============ -->`.
- **Colors:** change the variables at the top of `css/styles.css` (`--rust`, `--moss`, `--amber`, …).
- **Résumé:** the "Résumé (PDF)" buttons open `assets/Joyce-Dias-Resume.pdf` in a new tab.
  To update it, export a new PDF from your Word file (in Pages: File → Export To → PDF) and save it
  over that file with the same name.

## Preview locally

Open `index.html` in a browser, or from this folder run:

```bash
ruby -run -e httpd . -p 4173
```

and visit http://localhost:4173.

## Publishing

The site is hosted free on GitHub Pages from the `main` branch. Changes go live a minute or two after they are pushed.
