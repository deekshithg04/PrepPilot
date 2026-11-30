# PrepPilot

A personal, installable PWA for preparation tracking on Mac and Android.

## Run it
This is a static web app. It must be served over HTTPS (or localhost) for installation and offline caching.

### Easiest no-code hosting
1. Create a free account at Netlify.
2. Drag the entire `PrepPilot` folder into Netlify Drop: https://app.netlify.com/drop
3. Netlify gives you an HTTPS website address.
4. Open that address on your Mac and Android phone.

### Install
- Mac: Open the HTTPS address in Chrome or Safari. In Chrome use Install PrepPilot from the address bar / menu. In Safari use Add to Dock (where available).
- Android: Open in Chrome, tap the three-dot menu, then Install app or Add to Home screen.

## Features
- Preparations and deadlines (includes the five supplied VTU exams)
- Tasks, due dates, estimates, completion tracking
- Study timer and session history
- Dashboard, calendar, progress analytics
- Gemini assistant (add your own Gemini API key under Settings)
- Light and dark themes
- JSON export/import backup
- Offline app shell after first load

## Important limitations
- Data is stored locally in each browser/device. It does not automatically sync between Mac and Android yet. Use Settings → Export backup on one device and Import backup on the other.
- Gemini API key is stored locally in browser storage. Do not use this on shared/public devices. API usage may incur charges depending on Google's current terms and quota.
- The AI assistant provides advice; it does not silently modify tasks or schedules.
- This is a first working personal version, not a signed native macOS .dmg. It installs as a PWA on both platforms.

## Privacy
No account or server database is included. App data stays in browser local storage except messages you send to Gemini and any API key sent with those requests.
