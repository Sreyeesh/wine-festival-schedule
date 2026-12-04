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

- `<caption>` for "Wine Festival Schedule", styled to look like the white title bar
- `<th scope="col">` for Time and Event, with no headings inside cells
- plain text in `<td>` cells, styled with CSS
- links or plain text in the footer instead of `<h3>` headings

We also go further than the reference:

- an original visual design instead of the reference colours and fonts
- a Location column and a festival details section, which the reference doesn't have
- a layout that works on phones, which the reference doesn't

## Design decisions

To be filled in during the styling task (task 9), so the README can explain the design.

- **Colours:** _not decided yet_. List each colour with its role (background, text, accent) and the contrast ratio of each text and background pair.
- **Fonts:** _not decided yet_. Heading and body fonts, with fallbacks.
- **Layout:** _not decided yet_. How the table looks on a phone and on a wide screen.
- **Changes from the reference, and why:** _not decided yet_.

## Requirements

### Codecademy requirements

- [x] Starter code added (header, container, footer)
- [x] Schedule built as an HTML table inside the `.container` element
- [x] Table content matches the reference design
- [ ] Page is styled (with an original design, see "Design decisions")

### Portfolio extras

- [ ] Each event shows its location
- [ ] Festival details section above the schedule
- [ ] Design decisions are recorded in this plan
- [ ] Text colour contrast meets WCAG AA (at least 4.5:1 for normal text)
- [x] Table uses `<caption>`, `<thead>`, `<tbody>`, and `scope` on header cells
- [ ] Heading levels are in order (no skipped levels)
- [ ] Page passes HTML validation
- [ ] Table is readable on a phone screen
- [ ] Page can be used with a keyboard only
- [ ] Lighthouse accessibility score of 90 or higher

## Workflow

- Trunk-based development: `main` is the only long-lived branch and is always releasable
- Every change goes through a short-lived branch and a pull request
- Conventional commits (`feat:`, `fix:`, `style:`, `docs:`, `ci:`, `chore:`)
- Pull requests must pass CI before merging
- Squash merge, then delete the branch

## Definition of Done

- [ ] All requirements above are checked off
- [ ] CI passes on `main`
- [x] `main` is protected by a ruleset
- [ ] Site is live on GitHub Pages
- [ ] README has a screenshot, the live link, the reference design next to the final design with the reasons for the changes, and a short summary of what was built and learned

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
| 8 | Add a festival details section | `feat/festival-details` | `feat:` |
| 9 | Design and style the page | `style/table-layout` | `style:` |
| 10 | Make the table responsive | `style/responsive-table` | `style:` |
| 11 | Accessibility check and fixes | `fix/accessibility` | `fix:` |
| 12 | Deploy to GitHub Pages | `ci/deploy-pages` | `ci:` |
| 13 | Write README | `docs/readme` | `docs:` |
