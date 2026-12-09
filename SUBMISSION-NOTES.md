# TASK-FSD-01 Submission Notes & Test Log

## 1. Summary of Changes
- Replaced the sample About section text with my personal introduction (Gowtham Selvakumar, 3rd-year B.E. ECE student at VSB Engineering College, Karur).
- Added a featured project card titled "Online Quiz Application" with a clear description and technology tags.
- Applied responsive CSS (`max-width: 840px` container, `clamp()` typography, flexible padding, and a `@media (max-width: 600px)` breakpoint) so the layout remains readable on both mobile (360px) and desktop (1280px+) screens without horizontal overflow.

## 2. Test Cases (Dummy Data Verification)
- **Ordinary Case:** Tested standard viewport widths (`1280x800` desktop and `375x812` mobile) with normal paragraph lengths. All text wrapped cleanly inside cards with readable contrast.
- **Boundary / Failure Case:** Tested with an extra-long single continuous string / long dummy description inside the project card at `320px` narrow mobile width to ensure `box-sizing: border-box` and responsive padding prevent horizontal page scrollbars.

## 3. One Thing Learned
- Using fluid CSS units (`clamp()`, relative `rem` padding, and `max-width` containers) alongside a mobile media query keeps a two-section layout clean and readable across narrow and wide screens without needing complex JavaScript.
