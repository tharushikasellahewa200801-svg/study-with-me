# Blush Study Planner

A pastel-pink, study-management-only planner that runs locally in your browser.

## Features
- Dashboard with today's tasks, weekly overview and study-time summary
- Create, edit, complete, search, filter and delete study tasks
- Add study sessions to a timetable
- Organise tasks and sessions by subject
- Progress statistics and recently completed tasks
- JSON backup export and import
- Data stored in this browser on this device using `localStorage`

## Setup (Windows, Mac or Linux)
1. Download and extract `blush-study-planner.zip`.
2. Open the extracted `pastel_study_planner` folder.
3. Double-click `index.html` to open the planner in Chrome, Edge, Firefox or Safari.
4. Start by adding subjects, then tasks and study sessions.

No installation, account, server or command line is required.

## Important storage notes
- Your planner data is saved in the browser's local storage on this device. It is not uploaded to a server.
- Use **Export backup** regularly to download a JSON backup.
- To move your planner to another browser or device, open the planner there and choose **Import backup**.
- Clearing browser site data, using private/incognito mode, or resetting the browser profile may erase saved planner data.
- The page uses Google Fonts when internet is available; if offline, it falls back to system fonts. All planner functionality works offline after the files are downloaded.

## Files
- `index.html` — page structure and forms
- `styles.css` — responsive pastel-pink styling
- `app.js` — planner functionality and local storage
