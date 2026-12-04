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

Fill this in after studying the preview page.

- Table title or caption:
- Columns:
- Rows:
- Cells that span rows or columns:
- Colors:
- Fonts:
- Behavior on a narrow screen:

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
| 6 | Style the table | `style/table-layout` | `style:` |
| 7 | Make the table responsive | `style/responsive-table` | `style:` |
| 8 | Accessibility check and fixes | `fix/accessibility` | `fix:` |
| 9 | Deploy to GitHub Pages | `ci/deploy-pages` | `ci:` |
| 10 | Write README | `docs/readme` | `docs:` |
