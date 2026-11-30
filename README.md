# PrepPilot

A personal installable PWA for preparation tracking on Mac and Android.

## Deploy with GitHub + Netlify

1. Push the contents of this project folder to your GitHub repository.
2. In Netlify, choose **Add new site → Import an existing project**.
3. Connect GitHub and select your PrepPilot repository.
4. Netlify should detect `netlify.toml`. Keep the publish directory as `.` and functions directory as `netlify/functions`.
5. Deploy the site.
6. In Netlify, open **Site configuration → Environment variables**.
7. Add an environment variable:
   - Key: `GEMINI_API_KEY`
   - Value: your key from [Google AI Studio](https://aistudio.google.com/app/apikey)
8. Save the variable and trigger a fresh deploy (Deploys → Trigger deploy → Deploy site).

Do not put the Gemini key in GitHub, `index.html`, or any browser setting. The Netlify Function reads it from the server-side environment and forwards requests to Google.

## Install
- Mac: open the deployed HTTPS URL in Chrome and choose Install PrepPilot. Safari may offer Add to Dock depending on macOS version.
- Android: open the URL in Chrome, tap the three-dot menu, then Install app / Add to Home screen.

## Features
- Five supplied VTU exam preparations
- Tasks, deadlines, study timer and session history
- Dashboard, calendar and progress analytics
- Gemini AI assistant using `gemini-3.8-flash` through Google's Interactions API
- Light and dark themes
- JSON export/import backup
- Offline app shell after first load

## Gemini security and privacy
- The browser sends chat text and relevant study context to `/.netlify/functions/gemini`.
- The Netlify Function reads `GEMINI_API_KEY` from Netlify environment variables. The key is not sent to the browser, stored in localStorage, or included in the Git repository.
- The function calls Google's Interactions API using `gemini-3.8-flash`.
- Requests set `store: false`, so this integration asks Google not to store Interaction records. Google still processes the request to generate the answer.
- Keep your GitHub repository private if you prefer not to publish your source code.
- The function is publicly reachable on your deployed site. Because this personal version has no user login, someone who knows the site URL could attempt to use its AI endpoint and consume your API quota. Do not share the URL widely; for a public launch, add authentication and stronger server-side rate limiting.
- API usage is subject to Google's current pricing, quotas and terms.

## Data and limitations
- Preparations, tasks, sessions and chat history are stored locally in each browser/device. They do not automatically sync between Mac and Android. Use Settings → Export backup and Import backup to move data.
- On first launch after updating, PrepPilot removes the legacy Gemini API key and model setting saved by the first version from that browser's local app data. Your preparations, tasks, sessions and messages are preserved.
- AI is advisory only. It cannot silently change tasks or schedules.
- This is a PWA, not a signed native macOS `.dmg`.
