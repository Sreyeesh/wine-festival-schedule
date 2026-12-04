# Wine Festival Schedule

[![HTML validation](https://github.com/Sreyeesh/wine-festival-schedule/actions/workflows/html-validation.yml/badge.svg)](https://github.com/Sreyeesh/wine-festival-schedule/actions/workflows/html-validation.yml)
[![Lint](https://github.com/Sreyeesh/wine-festival-schedule/actions/workflows/lint.yml/badge.svg)](https://github.com/Sreyeesh/wine-festival-schedule/actions/workflows/lint.yml)
[![Deploy to GitHub Pages](https://github.com/Sreyeesh/wine-festival-schedule/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/Sreyeesh/wine-festival-schedule/actions/workflows/deploy-pages.yml)

A responsive schedule page for the (fictional) Annual Aguillar Family Wine Festival, built with semantic HTML and CSS.

**Live site:** https://sreyeesh.github.io/wine-festival-schedule/

![The festival page on a desktop screen: a wine-red header, an About the festival section with date, hours and venue, and the schedule table](images/screenshot-desktop.png)

## About

This started as the "Wine Festival Schedule" project from Codecademy's Web Development Foundations course: build a table that shows five festival events and their times. I treated it as a small client project instead. The content comes from the brief, but the design is my own, the page works on phones and with screen readers, and every change went through a pull request with automated checks.

- **Schedule table** with times, events and a Location column, built as a real data table (`<caption>`, `<thead>`, `<tbody>`, `scope` on header cells)
- **Festival details** section with the date, hours and venue
- **Original wine and cream design** with WCAG AA contrast on all text
- **Phone first:** no sideways scrolling from 320px wide up
- **Lighthouse:** Accessibility 100, Best Practices 100, SEO 100, Performance 99
- **Link previews:** meta description, favicon and Open Graph tags

## Reference vs. my design

| Codecademy reference | My design |
|---|---|
| ![The Codecademy reference: navy background, brown bordered table, all text in uppercase Oswald](images/reference.png) | ![My design on a phone: cream background, wine-red header, festival details and a three-column schedule](images/screenshot-phone.png) |

| Reference | My design | Why |
|---|---|---|
| Navy background, brown borders | Cream background, wine and gold accents | Fits a wine festival, and gives much stronger text contrast (body text is 15.3:1) |
| Oswald, everything uppercase | Playfair Display headings, Source Sans 3 body, uppercase only for column headings | Long uppercase text is harder to read; the serif headings feel like a wine label |
| Fixed 150px and 300px columns | Fluid table in a centred column | The reference is wider than a phone screen |
| Title made from a `<th colspan="2">` with an `<h1>` inside, and `<h2>`/`<h3>` in cells | `<caption>` with an `<h2>`, plain text in cells | One `<h1>` per page, headings in order, and the table reads correctly in a screen reader |
| Brown cell borders | Alternate row shading | A lighter look that is still easy to follow across a row |
| Time and event only | Added a Location column and festival details | Attendees need to know where things happen, not only what and when |

The full colour, font and layout decisions, with contrast ratios, are in [`docs/PLAN.md`](docs/PLAN.md#design-decisions).

## Accessibility

- Landmarks: `<header>`, `<main>`, `<footer>`, and a labelled `<section>`; no content sits outside them
- Headings in order: `<h1>` title, then an `<h2>` for each section, including one inside the table caption so the schedule can be found by heading navigation
- The table's accessible name comes from its caption, and `scope="col"` / `scope="row"` let a screen reader announce each cell with its time and column
- Every text colour passes WCAG AA; gold is only used for decorative lines
- A visible focus outline is ready for any links added later

## How it was built

I ran it like a small team project, even working alone:

- **Plan first:** goal, scope, requirements and a task list in [`docs/PLAN.md`](docs/PLAN.md)
- **One task = one GitHub issue = one short-lived branch = one pull request**, with conventional commit messages (`feat:`, `style:`, `fix:`, `docs:`, `ci:`)
- **Protected `main`:** a ruleset blocks direct pushes and only allows squash merges once checks pass
- **CI on every pull request:**
  - HTML validation with the W3C Nu HTML Checker
  - Linting with HTMLHint and Stylelint (`stylelint-config-standard`)
- **Continuous deployment:** every merge to `main` publishes the site to GitHub Pages

## Project structure

```
index.html                 the page
css/style.css              all styles; colours, fonts and spacing as custom properties
favicon.svg                wine-glass icon
images/                    link preview image and README screenshots
docs/PLAN.md               plan, design decisions, accessibility results, task list
.github/workflows/         HTML validation, lint, and Pages deploy
.htmlhintrc                HTML lint rules
.stylelintrc.json          CSS lint rules
```

## Run it locally

No build step or dependencies. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server
```

Then visit http://localhost:8000.

## What I learned

- **Semantic HTML beats following instructions literally.** The course steps put headings inside table cells. Using `<caption>` and `scope` instead gave a page that validates, keeps one `<h1>`, and reads properly in a screen reader.
- **Design tokens make a design easy to reason about.** Defining colours as CSS custom properties, and checking each text and background pair for contrast, turned "does this look okay?" into numbers I could verify.
- **Test the smallest screen.** The table looked fine at 375px but scrolled sideways at 320px. Measuring the page width at several sizes found it; tighter cell padding below 480px fixed it.
- **Automated checks catch real mistakes.** Stylelint flagged a selector-order problem I would not have noticed, and the validator runs on every pull request.
- **A real Git workflow on a small project:** issues, branches, pull requests, protected `main`, CI, and deployment on merge.

## Credits

- Project brief and reference design: [Codecademy](https://www.codecademy.com/), Web Development Foundations
- Fonts: [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) and [Source Sans 3](https://fonts.google.com/specimen/Source+Sans+3) from Google Fonts
- The festival, its date, venue and locations are fictional
