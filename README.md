# LinearQuest — Gamified Linear Algebra Learning Platform (V4)

Companion learning platform for **Gamified Linear Algebra: A Handbook for AI Practitioners**.

Live site: https://expertsekhar.github.io/linearalgebra/  
GitHub repository: https://github.com/expertsekhar/linearalgebra

## V4 highlights
- All 30 chapters grouped into five parts.
- Dedicated hands-on interactive experiment in every chapter (30 chapter-wise labs).
- Chapter-specific Python/NumPy starter code: load it directly into the browser Python lab and run it with Pyodide.
- Worked examples, learning objectives, chapter missions and XP rewards.
- Practice arena, vector and matrix playgrounds, six AI project guides, badges and progress tracking.
- Export/import learning progress as JSON.

## Deploy / update GitHub Pages
1. Download and unzip this package.
2. Open the `linearquest` folder.
3. Upload and replace `index.html`, `styles.css`, `app.js`, and `README.md` in the repository root (`expertsekhar/linearalgebra`).
4. Commit the changes to the `main` branch.
5. Wait for GitHub Pages to finish deployment, then hard-refresh the site (Ctrl+Shift+R / Cmd+Shift+R).

## Browser Python lab
The Python lab uses Pyodide 0.27.7 from jsDelivr. An internet connection is required to load the runtime and NumPy the first time. Each chapter's **Load code in Python lab** button loads its matching starter script. The JavaScript chapter experiments work without waiting for Pyodide.

## Progress and privacy
Progress is stored in the current browser using localStorage. It is not synced to a server or across devices. Use Export / Import in Achievements to move progress manually. The Python runtime executes in the browser; do not paste secrets or sensitive information into code.

## Technical notes
- Static HTML, CSS and JavaScript; no backend or account required.
- No external API keys are embedded.
- Test JavaScript syntax with `node --check app.js` before publishing.
