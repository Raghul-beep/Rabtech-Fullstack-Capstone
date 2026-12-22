# RabTech Full-Stack Web Application — Architecture & Accessibility Foundation

A scalable, accessibility-first monorepo foundation built for the **RabTech Academy Full Stack Web Development** virtual internship (Module 02).

- **Intern:** Raghul A
- **Intern ID:** `RAB-2026-4AE9C2B5D5`
- **Audited Public Portal:** Anna University (`https://www.annauniv.edu/`)

---

## Repository Architecture Tree

```text
rabtech-fullstack-capstone/
├── client/                              # Frontend UI (Semantic HTML5, Design Tokens CSS, ES6+ JS)
│   ├── assets/                          # Images, icons, and static media
│   ├── css/                             # Modular stylesheets and :root design tokens
│   ├── js/                              # API client (api.js) and DOM/state logic (app.js)
│   └── index.html                       # Accessible semantic entry point
├── server/                              # Backend API layer (planned REST endpoints)
│   ├── controllers/                     # Request handlers and business logic
│   └── routes/                          # API route definitions
├── docs/                                # Audits, architecture notes, and visual evidence
│   ├── screenshots/                     # DevTools, Console, and Lighthouse captures
│   ├── accessibility-audit-template.csv # 5-issue WCAG 2.1 audit worksheet
│   └── audit-report.md                  # Full accessibility & architecture audit report
├── test/                                # W3C validation proofs and accessibility checklists
└── README.md                            # Architecture overview, boundaries, and setup guide
```

---

## Module Boundaries

- **`client/`**: Owns UI presentation, WCAG 2.1 accessibility compliance, mobile-first responsive layouts, and client-side state (`localStorage`). Contains no database credentials or server secrets.
- **`server/`**: Owns REST API contracts, authentication logic, and data persistence. Fully decoupled from frontend rendering.
- **`docs/`**: Single source of truth for the public website audit, evidence screenshots, and remediation tracking.
- **`test/`**: Stores W3C HTML validation proofs, keyboard-navigation checklists, and test artifacts.

---

## Local Setup

1. Clone the repository:
   ```bash
git clone [https://github.com/Raghul-beep/rabtech-fullstack-capstone.git](https://github.com/Raghul-beep/rabtech-fullstack-capstone.git)
   cd rabtech-fullstack-capstone
   ```
2. Open the folder in **VS Code**.
3. Right-click `client/index.html` and select **Open with Live Server** (or run `python -m http.server 8000` inside the `client/` directory).

---

## First Vertical Feature Slice

**Accessible Catalog Dashboard (Modules 03 → 05):**
1. **Semantic Structure (`client/index.html`)**: Accessible multi-page dashboard layout using `<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`, data tables, and keyboard-accessible modals.
2. **Design Tokens & Responsive CSS (`client/css/style.css`)**: Mobile-first CSS Grid/Flexbox across `320px`, `768px`, `1024px`, and `1440px` breakpoints with `:root` tokens and dark/light theming.
3. **Dynamic JS & REST API (`client/js/`)**: Modular `api.js` and `app.js` using `async/await` `fetch()` calls, real-time search/filtering, loading skeletons, error banners, and `localStorage` persistence.
````[cite: 1, 2, 3, 4, 5]

Once that's saved, you're ready to run `git add .`, `git commit`, and `git push`!
