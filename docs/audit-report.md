\# Accessibility \& Architecture Audit Report



\- \*\*Target Website:\*\* Anna University Official Portal (`https://www.annauniv.edu/`)

\- \*\*Audit Date:\*\* December 22, 2026

\- \*\*Tools Used:\*\* Browser DevTools Lighthouse (Desktop), Keyboard-Only Navigation (`Tab`, `Shift+Tab`, `Enter`, `Esc`)

\- \*\*Lighthouse Accessibility Score:\*\* `\[XX/100]`



\## Documented Issues



| ID | Page / Component | WCAG 2.1 Reference | Evidence | Severity | User Impact | Recommended Fix |

| :--- | :--- | :--- | :--- | :--- | :--- | :--- |

| \*\*WEB-001\*\* | Homepage Hero Carousel \& Notice Banners | `1.1.1 Non-text Content` | `docs/screenshots/lighthouse-alt-text.png` | \*\*High\*\* | Screen reader users cannot understand informational banner images lacking `alt` attributes. | Add descriptive `alt` text to informative images and `alt=""` to decorative ones. |

| \*\*WEB-002\*\* | Top Navigation Bar \& Dropdown Menus | `2.1.1 Keyboard` | Manual `Tab`/`Enter` pass on homepage header | \*\*High\*\* | Keyboard-only users cannot easily open hover-only dropdowns or track focus. | Support `Enter`/`Space` toggling and add a visible `:focus-visible` outline. |

| \*\*WEB-003\*\* | Scrolling News Ticker \& Footer Links | `1.4.3 Contrast (Minimum)` | `docs/screenshots/lighthouse-contrast.png` | \*\*Medium\*\* | Low-vision users struggle to read low-contrast text on colored backgrounds. | Update CSS colors to meet at least a 4.5:1 contrast ratio. |

| \*\*WEB-004\*\* | Homepage Main Content Headings | `1.3.1 Info and Relationships` | `docs/screenshots/lighthouse-headings.png` | \*\*Medium\*\* | Screen reader users lose document structure when heading levels are skipped. | Use sequential `<h1>` → `<h2>` → `<h3>` tags and style sizes via CSS. |

| \*\*WEB-005\*\* | Quick Links / Search \& Icon Buttons | `4.1.2 Name, Role, Value` | `docs/screenshots/lighthouse-aria.png` | \*\*High\*\* | Assistive tech cannot announce the purpose of unlabeled inputs or icon buttons. | Pair inputs with `<label>` tags and add `aria-label` to icon buttons. |



\## Architecture Takeaways for Our Project

To avoid these issues in our full-stack build (`client/`):

1\. Use strict semantic HTML5 landmarks (`<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`) from Module 03 onward.

2\. Centralize accessible color contrast pairs inside `:root` CSS design tokens in Module 04.

3\. Keep styles external and load scripts with `defer` to prevent render-blocking bottlenecks.

