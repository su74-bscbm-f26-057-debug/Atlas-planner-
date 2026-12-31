# ATLAS Professional Weekly Planner

A study planner for students that brings classes, tasks, assignments and quizzes into one dashboard.

**Created by Shameer, Arooj Fatima and Alea for Superior University.**

**Live site:** :
https://github.com/su74-bscbm-f26-057-debug/Atlas-planner-

## Features
- Overview dashboard with completion rate, study streak and task status (pending or completed)
- Upcoming deadlines, overdue alerts and a reminder the day before something is due
- Weekly schedule, task manager, assignments (with PDF attachments) and quizzes
- Edit records, with undo after deleting
- Analytics, focus timer and night mode
- Rule-based study assistant with smart suggestions
- Backup and restore as a JSON file, including attached PDFs
- Add assignment reminders to your phone calendar
- Works on phones and computers

## Built with
HTML, CSS and JavaScript only. No frameworks and no server. Data is kept in the browser with LocalStorage, and attached PDFs with IndexedDB.

## Project structure
| File | Purpose |
|---|---|
| `index.html` | Page structure |
| `styles.css` | Design and animations |
| `app.js` | Logic, with sections marked by `=====` comments |

## Run it
Open `index.html` in a browser. No installation is needed.

## Your data
Everything stays in your browser and nothing is sent to a server. To move to another device, use **Data & settings → Export backup**, then import the file on the new device. Backups include attached PDFs.

## Limitations
- No cloud sync; each browser keeps its own data.
- The study assistant follows built-in rules and is not an AI model.
- In-page notifications work only while the planner is open. Use **Add to calendar** for alerts when it is closed.

## Future improvements
- Grade tracker with subject averages
- Group-project sharing (needs a backend)
- Cloud sync between devices

## Credits
Created by Shameer, Arooj Fatima and Alea for Superior University. Parts of the code were written with AI assistance (Claude).
