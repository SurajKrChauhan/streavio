# Streavio

**Build better habits. Become better every day.**

Streavio is a responsive, local-first habit tracker designed to help you build consistency through daily check-ins, streaks, weekly activity, and a monthly calendar.

## Features
- Create, edit, complete, and delete habits
- Organize habits by category
- Daily progress percentage and completion overview
- Per-habit streaks and best current streak
- Seven-day activity chart
- Monthly consistency calendar
- Export and restore data using JSON backups
- Responsive glass-style interface for desktop and mobile
- Browser localStorage persistence; no account or backend required

## Run locally
No dependencies or build tools are required. Clone or download the repository and open `index.html` in a modern browser.

Optional local server:
```bash
python -m http.server 8000
```
Then open http://localhost:8000.

## Data & privacy
Your habits are stored in your browser on the device you use. This version has no cloud sync or server-side database. Use **Backup** to move your data to another browser or device.

## Deploy
Import this repository into Vercel, Netlify, or GitHub Pages. It is a static site and requires no build command.

## Structure
- `index.html` — complete app (HTML, CSS, JavaScript)
- `README.md` — project documentation
- `.gitignore` — common local files to ignore

## Roadmap
- [x] Habit management and daily completion
- [x] Streaks, weekly activity, and monthly calendar
- [x] JSON backup and restore
- [ ] Optional cloud sync and accounts
- [ ] Reminders and recurring goals

---
Made with focus and consistency by **Suraj Kumar Chauhan**.
