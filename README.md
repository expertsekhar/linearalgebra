# LinearQuest V3 — Interactive Gamified Linear Algebra Platform

Companion website for **Gamified Linear Algebra: A Handbook for AI Practitioners** by Satya Sekhar Das Mandal.

## What's included
- Dashboard with XP, ranks, badges and chapter progress
- All 30 chapters grouped into five parts
- Chapter missions with objectives and practical tasks
- A worked example and explanation for every chapter
- Practice arena with instant feedback and XP
- Interactive vector, matrix transformation and dot-product laboratories
- In-browser Python 3 + NumPy coding lab powered by Pyodide
- Six guided AI project briefs
- Progress export/import as a JSON file
- Responsive layout for desktop and mobile
- Local browser progress storage

## Run locally
Open `index.html` or run:

```bash
python -m http.server 8000
```

Visit `http://localhost:8000`.

## Deploy to GitHub Pages
Upload `index.html`, `styles.css`, `app.js`, and `README.md` to the root of `expertsekhar/linearalgebra`. Then open **Settings → Pages**, select **Deploy from a branch**, branch `main`, folder `/(root)`, and save.

Expected URL: https://expertsekhar.github.io/linearalgebra/

## Python lab
The Python lab loads Pyodide 0.27.7 from jsDelivr and loads NumPy on first run. It needs an internet connection. Code runs in the user's browser. It is intended for learning and experimentation, not secure execution of untrusted code. Do not enter secrets or sensitive data. Large computations may be limited by browser memory and device performance.

## Progress portability
Learner progress is saved in browser localStorage. Use **Achievements → Export progress** to download a JSON backup, and **Import progress** to restore it in another browser. There is no cloud account or cross-device automatic sync in this static version.

## Cloud synchronisation
True multi-device synchronisation requires a backend identity and database service (for example, Firebase or Supabase), project configuration, security rules and privacy decisions. This package deliberately does not include hard-coded credentials or pretend that local storage is cloud sync.

## Companion repository
https://github.com/expertsekhar/linearalgebra
