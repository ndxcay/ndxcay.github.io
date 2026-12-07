# ndxcay.github.io
# UNITEN & UPM Undergraduate GPA & CGPA Planner

A fast, zero-backend, dark-mode GPA, CGPA, and target grade planner built for undergraduate students at **Universiti Tenaga Nasional (UNITEN)** and **Universiti Putra Malaysia (UPM)**.

All calculations run locally in the browser with automatic `localStorage` persistence—no sign-ups, no servers, and complete student data privacy.

---

## Features

* **Dual University Presets & Themes**
  * **UNITEN:** Electric blue dark theme with UNITEN's 12-tier 2-decimal grading scale (`A+`/`A` = `4.00` down to `F` = `0.00`) and `3.50` Dean's List threshold.
  * **UPM:** Minimal burgundy dark theme with UPM's 11-tier 3-decimal grading scale (`A` = `4.000` down to `F` = `0.000`) and `3.750` First Class / Dean's List threshold.
  * Independent workspace storage for each university with one-click switching.
* **Target CGPA & "What Do I Need?" Solver**
  * Set a target CGPA via slider or direct input to view your quality point buffer, required GPA across planned semesters, and a forward-looking **Future Semester Simulator** for upcoming credit loads.
* **Carry Mark → Final Exam Solver**
  * Enter your coursework carry marks earned and maximum carry weight (`Final Weight` auto-calculates as `100 - Carry Max`) to see exact final exam marks and percentages needed for each grade tier.
* **3-State Semester Tracking & Visibility Controls**
  * Track semesters as **Current Semester (In Progress)**, **Completed Semester**, or **Planned Semester**.
  * Collapse/expand the left semester sidebar, hide semesters to test "what-if" scenarios without deleting data, and undo/redo up to 40 actions (`Ctrl+Z` / `Ctrl+Y`).
* **Export & Backup**
  * Download a high-resolution **Scorecard PNG** (with optional student name) or export/import full workspace backups as JSON.

---

## Quick Start

### Use Online (GitHub Pages)
Visit the live deployment at:
`https://<your-username>.github.io/<your-repo-name>/`

### Run Locally
1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Safari, Firefox). No build step or dependencies required.

---

## Deploying on GitHub Pages

1. Push `index.html`, `README.md`, and `LICENSE` to a public GitHub repository.
2. Open your repository **Settings** → **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
4. Your site will go live within 1–2 minutes at `https://<your-username>.github.io/<your-repo-name>/`.

---

## Privacy

This application has no backend database or analytics tracking. All courses, carry marks, and settings are stored exclusively inside your browser's `localStorage`. Sharing the URL never exposes your personal grades to other users.

---

## License

Released under the [MIT License](LICENSE).
