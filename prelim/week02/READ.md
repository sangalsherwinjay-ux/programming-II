# Hands-On Activity 02: Bootstrap Student Academic Dashboard (Part 1)

## Activity Description

This activity improves the Student Academic Dashboard from Hands-On Activity 01 by integrating Bootstrap 5 through its CDN. The original HTML and CSS website was rebuilt into a responsive, mobile-friendly dashboard using Bootstrap containers, rows, columns, cards, buttons, images, and utility classes. The Week 1 activity was kept unchanged in `prelim/week-01`.

## Learning Objectives

- Integrate Bootstrap 5 into an existing HTML project using the CDN.
- Implement responsive layouts using Bootstrap containers, rows, and columns.
- Apply Bootstrap breakpoints for different screen sizes.
- Create responsive information sections and summary cards.
- Apply Bootstrap typography, colors, spacing, and display utilities.
- Test website responsiveness on mobile, tablet, and desktop screens.
- Document, commit, and push completed source code to GitHub.

## Technologies Used

- HTML5
- CSS3 (small custom `style.css` for extra improvements)
- Bootstrap 5.3 (CDN: CSS and JavaScript bundle)
- Git and GitHub
- Visual Studio Code
- Browser Developer Tools

## Bootstrap Components and Utilities Implemented

**Layout:** `container`, `row`, `col-12`, `col-md-4`, `col-md-6`, `col-md-8`, `col-lg-3`, `col-lg-4`, `col-sm-6`, gutters (`g-3`, `g-4`)

**Components:** cards (`card`, `card-body`, `card-title`, `text-bg-*`), buttons (`btn`, `btn-light`, `btn-outline-light`, `btn-sm`), badges (`badge`), `table`, `table-responsive`

**Typography and color:** `fw-bold`, `fw-semibold`, `fs-2` to `fs-6`, `display-4`, `text-center`, `text-muted`, `text-primary`, `text-danger`, `bg-primary`, `bg-light`, `bg-dark`, `text-white`

**Spacing:** `m-0`, `mb-*`, `mt-*`, `p-4`, `px-3`, `py-3`

**Display and alignment:** `d-flex`, `flex-wrap`, `flex-column`, `justify-content-between`, `align-items-center`, `gap-*`

**Other:** `img-fluid`, `rounded`, `shadow-sm`, `border-start`, `sticky-top`

## Responsive Design Features

- The student profile image and information sit side by side on tablet and desktop, and stack vertically on mobile.
- The four summary cards show four per row on desktop (`col-lg-3`), two per row on tablet (`col-md-6`), and one per row on mobile (`col-12`).
- Announcement cards sit in three columns on large screens and stack on smaller screens.
- Tables are wrapped in `table-responsive`, so they scroll inside their own card and do not cause horizontal scrolling for the whole page.
- The profile image uses `img-fluid` and resizes without distortion.

## Screenshots

### Mobile (375 px)
![Mobile screenshot](screenshots/mobile-375.png)

### Tablet (768 px)
![Tablet screenshot](screenshots/tablet-768.png)

### Desktop (1440 px)
![Desktop screenshot](screenshots/desktop-1440.png)

## Learning Reflection

Bootstrap showed me how much faster it is to build a responsive layout with the grid system instead of writing every media query by hand. Using classes like `col-12 col-md-6 col-lg-3` made my summary cards rearrange themselves across mobile, tablet, and desktop screens. Utility classes for spacing, colors, and typography also let me style elements directly in the HTML, which made my Week 1 dashboard look cleaner and more consistent. I still kept a small custom CSS file for extra touches, so I learned that Bootstrap and my own CSS can work together.