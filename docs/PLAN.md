# Project Plan: Wine Festival Schedule

## Goal

Build a responsive web page that shows the schedule for the Annual Aguillar Family Wine Festival, so attendees can quickly see what is happening, when, and where.

## Background

- **Client:** The Aguillar Family
- **Users:** Festival attendees
- **Source:** Codecademy, Web Development Foundations, "Wine Festival Schedule" project
- **Reference design:** The Codecademy preview page (linked from the project brief)
- **Portfolio angle:** the content comes from the brief, but the visual design is original. The reference is a starting point, not a target, and the README shows how the final design differs from it and why.

## Scope

### In scope

- Schedule displayed as a semantic HTML table
- A Location column, so the table shows where each event happens, not only what and when
- A short festival details section above the schedule (for example the date, the venue, and a line about the Aguillar family)
- Page header and footer, based on the Codecademy starter code
- An original visual design (own colours and fonts), recorded under "Design decisions"
- Layout designed for phones first, then wider screens
- Accessibility basics (keyboard and screen reader friendly)
- Automated checks on every pull request
- Live site on GitHub Pages
- Finishing touches for sharing: a meta description, a favicon, and Open Graph tags so links show a preview card

### Out of scope (for now)

- Filtering or sorting the schedule
- Ticket booking or sign-up forms
- Backend, database, or user accounts

## Reference design notes

What the Codecademy reference shows. This is the starting point; the final design is described under "Design decisions".

From the preview page: https://content.codecademy.com/courses/learn-html-tables/index.html

- Page header: "Annual Aguillar Family Wine Festival"
- Table title or caption: "Wine Festival Schedule", shown as a white bar across the top of the table
- Columns: Time, Event
- Rows:
  | Time | Event |
  |------|-------|
  | 12:00 PM | Welcome Reception |
  | 01:00 PM | Storytelling & Tasting |
  | 02:00 PM | Wine Luncheon |
  | 03:00 PM | Aguillar Family Wines |
  | 04:00 PM | Wine & Cheese Tasting |
- Cells that span rows or columns: only the title, which spans both columns
- Footer: three items in one line: Contact, Location, Privacy Policy
- Colors: page background `#242f44` (dark navy), text white, borders and title text `#8c6b48` (brown), title bar background white
- Fonts: Oswald (Google Fonts), sans-serif fallback; header cells and events in uppercase
- Behavior on a narrow screen: not designed for it; columns are fixed at 150px and 300px, which is wider than a phone

### Where we differ from the reference (on purpose)

The reference puts `<h1>`, `<h2>` and `<h3>` headings inside table cells and uses a `<th colspan="2">` as the table title. That gives the page two `<h1>`s and breaks heading order. We use:

- `<caption>` for "Wine Festival Schedule", with an `<h2>` inside it so the schedule shows up when navigating by headings
- `<th scope="col">` for Time and Event, with no headings inside cells
- plain text in `<td>` cells, styled with CSS
- links or plain text in the footer instead of `<h3>` headings

We also go further than the reference:

- an original visual design instead of the reference colours and fonts
- a Location column and a festival details section, which the reference doesn't have
- a layout that works on phones, which the reference doesn't

## Design decisions

Decided in the styling task (task 9). The values live as custom properties at the top of `css/style.css`.

### Colours

A wine and cream palette, inspired by red wine and parchment labels.

| Token | Colour | Role | Contrast |
|-------|--------|------|----------|
| `--color-bg` | `#faf6f1` cream | Page background, header text | — |
| `--color-stripe` | `#f2e9df` | Alternate table rows, footer rule | — |
| `--color-text` | `#2a1b1e` near-black | Body text | 15.3:1 on cream, 13.7:1 on stripe |
| `--color-wine` | `#7a1f3d` wine red | Header band, caption, column headings, times, focus outline | 9.3:1 on cream, 8.4:1 on stripe; cream on wine 9.3:1 |
| `--color-muted` | `#6b5458` | Footer text | 6.4:1 on cream |
| `--color-gold` | `#b8894a` | Decorative rules only (header and column heading borders) | 2.9:1, so never used for text |

Every text pair passes WCAG AA (4.5:1), and most pass AAA (7:1).

### Fonts

- **Headings and caption:** Playfair Display (600, 700), a high-contrast serif that feels like a wine label. Fallback: Georgia, Times New Roman, serif.
- **Body and table:** Source Sans 3 (400, 600), a clear sans-serif for reading times and event names. Fallback: Segoe UI, system-ui, sans-serif.
- Both load from Google Fonts with `display=swap`, so text shows in the fallback font while they load.

### Layout

- A full-width wine header band with a gold rule, then a single centred column up to `42rem` wide.
- The table fills the column (`width: 100%`) with no fixed column widths. Times never wrap; event and location names wrap when space is tight.
- Rows are separated by alternate shading, not lines. Column headings are small uppercase text with a gold underline.
- The title scales with the screen (`clamp(1.75rem, 6vw, 2.75rem)`).
- Phone first: table cells have `0.5rem` padding on all sides, and get `1rem` side padding from `30em` (480px) up. The festival facts sit side by side when there is room and stack on narrow screens.
- Checked with no sideways scrolling at 320, 360, 375, 414, 768 and 1280px wide (task 10).

### Changes from the reference, and why

| Reference | This design | Why |
|-----------|-------------|-----|
| Dark navy background, brown borders | Cream background, wine and gold accents | Fits a wine festival, and gives much stronger text contrast |
| Oswald, everything in uppercase | Playfair Display headings, Source Sans 3 body, uppercase only for column headings | Uppercase body text is harder to read; the serif adds character |
| Fixed 150px and 300px columns | Fluid table in a centred column | The reference is wider than a phone |
| White title bar made from a `<th colspan="2">` with a heading inside | Styled `<caption>` | Keeps the table semantic and the heading order correct |
| Brown cell borders | Alternate row shading | Lighter look, still easy to follow a row |

## Accessibility check

Done in task 11.

- **Lighthouse** (live site and branch): Accessibility 100, Best Practices 100, SEO 100, Performance 99.
- **Headings:** `<h1>` page title, then `<h2>` "About the festival" and `<h2>` "Wine Festival Schedule" (inside the table caption). No levels skipped.
- **Landmarks:** `<header>`, `<main>`, `<footer>`, plus a labelled `<section>` for the festival details. No content sits outside a landmark.
- **Table:** its accessible name is "Wine Festival Schedule" (from the caption). Column headers use `scope="col"` and the times use `scope="row"`, so a screen reader reads each cell with its time and column.
- **Keyboard:** the page has no links, buttons or form fields, so everything can be read without a mouse and there is nothing to get stuck on. A visible `:focus-visible` outline is ready for any links added later.
- **Contrast:** every text pair passes WCAG AA (see "Design decisions").

## Requirements

### Codecademy requirements

- [x] Starter code added (header, container, footer)
- [x] Schedule built as an HTML table inside the `.container` element
- [x] Table content matches the reference design
- [x] Page is styled (with an original design, see "Design decisions")

### Portfolio extras

- [x] Each event shows its location
- [x] Festival details section above the schedule
- [x] Page has a meta description and a favicon
- [x] Shared links show a preview (Open Graph title, description, image and URL)
- [x] Design decisions are recorded in this plan
- [x] Text colour contrast meets WCAG AA (at least 4.5:1 for normal text)
- [x] Table uses `<caption>`, `<thead>`, `<tbody>`, and `scope` on header cells
- [x] Heading levels are in order (no skipped levels)
- [x] Page passes HTML validation
- [x] Table is readable on a phone screen
- [x] Page can be used with a keyboard only
- [x] Lighthouse accessibility score of 90 or higher

## Workflow

- Trunk-based development: `main` is the only long-lived branch and is always releasable
- Every change goes through a short-lived branch and a pull request
- Conventional commits (`feat:`, `fix:`, `style:`, `docs:`, `ci:`, `chore:`)
- Pull requests must pass CI before merging
- Squash merge, then delete the branch

## Definition of Done

- [x] All requirements above are checked off
- [x] CI passes on `main`
- [x] `main` is protected by a ruleset
- [x] Site is live on GitHub Pages
- [x] README has a screenshot, the live link, the reference design next to the final design with the reasons for the changes, and a short summary of what was built and learned

## Tasks

Each task becomes a GitHub issue and one short-lived branch.

| # | Task | Branch | Commit type |
|---|------|--------|-------------|
| 1 | Add HTML validation workflow | `ci/html-validation` | `ci:` |
| 2 | Protect `main` with a ruleset | (GitHub settings) | n/a |
| 3 | Add Codecademy starter code | `feat/starter-code` | `feat:` |
| 4 | Build table structure | `feat/schedule-table` | `feat:` |
| 5 | Add schedule data | `feat/schedule-rows` | `feat:` |
| 6 | Add HTML and CSS linting | `ci/lint` | `ci:` |
| 7 | Add a Location column | `feat/location-column` | `feat:` |
| 8 | Add a festival details section, meta description and favicon | `feat/festival-details` | `feat:` |
| 9 | Design and style the page | `style/table-layout` | `style:` |
| 10 | Make the table responsive | `style/responsive-table` | `style:` |
| 11 | Accessibility check and fixes | `fix/accessibility` | `fix:` |
| 12 | Deploy to GitHub Pages and add Open Graph tags | `ci/deploy-pages` | `ci:` |
| 13 | Write README | `docs/readme` | `docs:` |
