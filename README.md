# Sarvesh P — Personal Portfolio (EdBytes TASK-FSD-01)

A minimal, responsive two-section personal portfolio built by transforming the official EdBytes `TASK-FSD-01` HTML/CSS starter pack (`beginner-20261028`). It uses semantic HTML and pure CSS with zero JavaScript.

## Folder Structure

```text
task-fsd-01/
├── original/              # Untouched copy of the official starter pack
├── starter.zip            # Original downloaded starter archive
├── screenshots/           # Verification screenshots (1440px and 375px)
└── my-portfolio/          # Final GitHub Pages–ready project
    ├── .nojekyll          # Disables Jekyll processing on GitHub Pages
    ├── index.html         # Semantic two-section portfolio page
    ├── style.css          # Dark navy theme, responsive layout, media queries
    ├── app.js             # Intentionally empty (no JavaScript required)
    ├── PASS-CHECKLIST.md  # Completed mandatory checklist
    ├── README.md          # Project notes, test results, and deployment guide
    └── screenshots/
        ├── desktop-1440.png
        └── mobile-375.png
```

## What I Changed

- Replaced the placeholder header and sample About content in `index.html` with **Sarvesh P**'s introduction, academic details (**B.Tech Computer Science and Business Systems**, **VSB Engineering College**, expected graduation **2028**), and skills list (**Python**, **Java**, **HTML**, **CSS**, **SQL**, **Full Stack Development (Learning)**).
- Replaced the placeholder project card with **EduGuard AI – Academic Intelligence Platform**, including its description, platform capability highlights, and supported user roles (**Admin**, **Faculty**, **Students**).
- Styled the page in `style.css` using a minimal dark navy/black palette (`#060b14` background, `#0c1424` surfaces) with subtle blue accents (`#38bdf8` / `#60a5fa`), clear typographic hierarchy, CSS custom properties, and subtle hover transitions.
- Added responsive navigation (`About`, `Projects`), a skip-to-content accessibility link, `:focus-visible` outlines, `@media (prefers-reduced-motion: reduce)` handling, and breakpoints at `768px` (tablet) and `480px` (mobile).
- Kept the page strictly to two `<section>` elements (`#about` and `#projects`) and left `app.js` unreferenced and empty so the site requires zero JavaScript.
- Added `.nojekyll` and ensured all asset links use relative paths (`style.css`) for clean GitHub Pages hosting.

## One Thing I Learned

Running a boundary test with an unusually long unbroken name exposed a subtle mobile layout bug: `white-space: nowrap; flex-shrink: 0;` on the header brand link forced headless mobile Chrome to widen the layout viewport from `375px` to `417px`. Fixing the flex item with `min-width: 0; overflow: hidden;` on `.brand` and `text-overflow: ellipsis;` on `.brand-text` locked the layout cleanly at `375px` with zero horizontal overflow, even with extreme input strings.

## Verification & Test Results

Tested in headless Google Chrome with exact DevTools viewport emulation:

| Test Case | Viewport | `scrollWidth` | Horizontal Overflow | Header Height | Nav Wraps | Sections | Scripts Loaded | Min Text Size | Result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Portfolio (final) | `1440px` | `1440px` | No | `65px` | No | 2 (`about`, `projects`) | 0 | `13px` | Pass |
| Portfolio (final) | `768px` | `768px` | No | `65px` | No | 2 (`about`, `projects`) | 0 | `13px` | Pass |
| Portfolio (final) | `375px` | `375px` | No | `59px` | No | 2 (`about`, `projects`) | 0 | `13px` | Pass |
| Ordinary case (dummy data: `Alex Rivera`, `StudyPulse – Course Planner`) | `1440px` | `1440px` | No | `65px` | No | 2 | 0 | `13px` | Pass |
| Ordinary case (dummy data: `Alex Rivera`, `StudyPulse – Course Planner`) | `375px` | `375px` | No | `59px` | No | 2 | 0 | `13px` | Pass |
| Boundary case (dummy data: 31-char unbroken name, long URL token, 80+ char unbroken project title) | `1440px` | `1440px` | No | `65px` | No | 2 | 0 | `13px` | Pass |
| Boundary case (dummy data: 31-char unbroken name, long URL token, 80+ char unbroken project title) | `375px` | `375px` | No | `59px` | No | 2 | 0 | `13px` | Pass *(after header fix)* |

### Ordinary & Boundary Test Notes

- **Ordinary case (dummy data):** Replaced personal details with fictional data (`Alex Rivera`, `B.Sc Computer Science`, `StudyPulse – Course Planner`). Verified both sections, education card, skills list, and project card rendered cleanly with balanced spacing at `1440px` and `375px`.
- **Boundary case (dummy data):** Replaced content with extreme unbroken strings (`ChristopherAlexanderBartholomew`, a 70+ character URL token, `FullStackCloudAndArtificialIntelligenceEngineeringWorkflows`, and `SuperLongUnbrokenProjectTitleForOverflowVerification_AcademicIntelligencePlatformV2026`). Initially caused `innerWidth`/`scrollWidth` expansion to `417px` on mobile due to `nowrap` on `.brand`; after fixing `.brand` truncation, all text wrapped or ellipsized cleanly inside `375px` with `0` overflowing elements.

## Screenshots

- **Desktop (`1440px`):** `screenshots/desktop-1440.png`
- **Mobile (`375px`):** `screenshots/mobile-375.png`

## Deploying to GitHub Pages

1. Create a new repository on GitHub (or use your existing repo) and upload the contents of `my-portfolio/` to the repository root.
2. Push the files to the `main` branch.
3. In the repository, go to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose branch **`main`** and folder **`/ (root)`**, then click **Save**.
6. Wait a moment for GitHub Pages to publish your live URL. Because `.nojekyll` and relative paths are already configured, no build step or extra configuration is needed.
