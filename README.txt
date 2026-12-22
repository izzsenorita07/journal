PINKDAY PLANNER — setup

Included:
- Responsive pink planner dashboard for Android and laptop
- Calendar with editable reminders
- Mood tracker with one locked entry per date (no edit/delete controls)
- Focus timer that stores its end time and catches up when reopened
- Spotify / YouTube Music link launcher
- Notes, editable journal, picture gallery
- JSON export/import backup
- PWA manifest + service worker for install/offline shell

RUN LOCALLY:
1. Extract this folder.
2. Open index.html in a modern browser for local testing.
   Some install/offline features require HTTPS or localhost.
3. To install on Android and laptop, publish the folder to an HTTPS static host
   such as GitHub Pages. Open the published URL in Chrome/Edge and choose
   Install app / Add to Home screen.

IMPORTANT LIMITATIONS:
- Data is saved in browser storage on each device. Export/import the JSON backup
  to move data between phone and laptop. Automatic cloud sync is not included.
- The timer stores an absolute end time, so the display catches up after reopening.
  A browser cannot guarantee alarms/notifications while fully closed or force-stop.
- Music playback after closing Pinkday is provided by the official Spotify or
  YouTube Music app/browser, subject to that service's account and background rules.
  This project does not bypass subscription or playback restrictions.
- Gallery images are stored locally in browser storage. Use smaller images.
- Mood entries are intentionally locked in the normal interface. Clearing browser
  data can still erase local data, so export backups regularly.
