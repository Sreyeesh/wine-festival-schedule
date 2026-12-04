# Project Plan: Wine Festival Schedule

## Goal

Build a responsive web page that shows the schedule for the Annual Aguillar Family Wine Festival, so attendees can quickly see what is happening, when, and where.

## Background

- **Client:** The Aguillar Family
- **Users:** Festival attendees
- **Source:** Codecademy, Web Development Foundations, "Wine Festival Schedule" project
- **Reference design:** The Codecademy preview page (linked from the project brief)

## Scope

### In scope

- Schedule displayed as a semantic HTML table
- Page header and footer from the Codecademy starter code
- Styling that matches the reference design
- Layout that is readable on phones
- Accessibility basics (keyboard and screen reader friendly)
- Automated checks on every pull request
- Live site on GitHub Pages

### Out of scope (for now)

- Filtering or sorting the schedule
- Ticket booking or sign-up forms
- Backend, database, or user accounts

## Reference design notes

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
- plain text in `<td>` cells, styled with CSS to look like the reference
- links or plain text in the footer instead of `<h3>` headings

## Requirements

### Codecademy requirements

- [ ] Starter code added (header, container, footer)
- [ ] Schedule built as an HTML table inside the `.container` element
- [ ] Table content matches the reference design
- [ ] Styling matches the reference design

### Portfolio extras

- [ ] Table uses `<caption>`, `<thead>`, `<tbody>`, and `scope` on header cells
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
- [ ] `main` is protected by a ruleset
- [ ] Site is live on GitHub Pages
- [ ] README has a screenshot, the live link, and a short summary of what was built and learned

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
| 7 | Style the table | `style/table-layout` | `style:` |
| 8 | Make the table responsive | `style/responsive-table` | `style:` |
| 9 | Accessibility check and fixes | `fix/accessibility` | `fix:` |
| 10 | Deploy to GitHub Pages | `ci/deploy-pages` | `ci:` |
| 11 | Write README | `docs/readme` | `docs:` |
