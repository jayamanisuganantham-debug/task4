# Task 4 — Responsive Design Tokens & Mobile-First CSS Architecture

## Project
TaskFlow is a responsive dashboard demonstrating a token-based CSS architecture, CSS Grid, Flexbox, fluid typography, accessible interaction states, and responsive layouts.

## Files
- `index.html` — semantic dashboard markup and sample content.
- `style.css` — design tokens, light/dark theme variables, components, and responsive breakpoints.
- `screenshots/` — viewport reference previews for 320px, 768px, 1024px, and 1440px.

## Design tokens
All core colors, typography sizes, spacing values, radii, shadows, widths, and transitions are centralized in `:root`. A dark-theme token override is provided with `[data-theme="dark"]`.

## Responsive breakpoints
- 320–480px: single-column mobile layout; stacked call-to-action; compact project rows.
- 481–768px: mobile/tablet navigation; compact header; one-column content panels.
- 769–1024px: tablet layout with two-column statistic cards and stacked main panels.
- 1025–1440px and above: desktop sidebar, four-column stats, and two-column dashboard panels.

## CSS architecture
1. Tokens are declared once in `:root`.
2. Semantic component classes are grouped by layout area.
3. Desktop styles form the base layout, with focused media-query overrides for tablet and mobile.
4. Focus-visible, hover, and reduced-motion preferences are included.
5. Tables remain readable and can scroll within their own wrapper on narrow screens.

## Run locally
Open `index.html` in any modern browser. No build tools or dependencies are required.

## Responsive testing
Use browser developer tools and test at 320px, 768px, 1024px, and 1440px. Confirm:
- No page-level horizontal scrollbar at 320px.
- Navigation can scroll horizontally on small screens.
- Statistic cards and content panels reflow correctly.
- Table scrolling is contained within `.task-table-wrap`.

## Submission
Upload the complete project folder to a public GitHub repository and submit the repository URL to the Task 4 deliverable form.
