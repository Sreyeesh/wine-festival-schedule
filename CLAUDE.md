# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project

A static, responsive web page showing the schedule for the Annual Aguillar Family Wine Festival. It is a Codecademy project (Web Development Foundations, "Wine Festival Schedule") built to portfolio standard. The full plan, scope, requirements and task list are in `docs/PLAN.md`. Read it before starting a task.

## Stack and layout

- Plain HTML and CSS. No framework, no build step, no package manager.
- `index.html`: the single page
- `css/style.css`: all styles
- `js/`: reserved; the plan does not need JavaScript, so don't add any without a reason
- `docs/PLAN.md`: project plan and task list

To view the page, open `index.html` in a browser or serve the folder (for example `python3 -m http.server`).

## Rules for the markup

- The schedule is a semantic HTML `<table>` inside the `.container` element from the Codecademy starter code.
- Use `<caption>`, `<thead>`, `<tbody>`, and `<th scope="col|row">` on header cells.
- Keep heading levels in order with none skipped.
- Content comes from the Codecademy brief, plus a Location column and a festival details section. The visual design is original: the Codecademy reference (recorded under "Reference design notes" in `docs/PLAN.md`) is a starting point, not a target. Record design choices under "Design decisions" in `docs/PLAN.md`.
- The page must pass HTML validation, work with a keyboard only, be readable on a phone, and score 90 or higher for accessibility in Lighthouse.
- Out of scope: filtering or sorting, booking or sign-up forms, and any backend.

## Workflow

- Trunk-based: `main` is always releasable. Never commit directly to `main`.
- One task from `docs/PLAN.md` = one GitHub issue = one short-lived branch, named as in the task table (for example `feat/schedule-table`).
- Conventional commits: `feat:`, `fix:`, `style:`, `docs:`, `ci:`, `chore:`.
- Every change goes through a pull request that must pass CI; squash merge, then delete the branch.
- When a task is done, tick its boxes in `docs/PLAN.md` in the same PR.
