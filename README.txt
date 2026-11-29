# DaySpark Android Web App

## Included
- Daily tasks grouped into Morning, Afternoon, Evening
- Completion percentage and task counts
- Personal goals with progress controls and target dates
- Daily history and overall completion summary
- Reminder preferences and browser notification test
- Local device storage and offline caching

## Publish and install
1. Upload all four files (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`) to the same folder on a static web host that provides HTTPS.
2. Open the HTTPS site in Chrome on Android.
3. Tap **Install app** in DaySpark, or Chrome menu ⋮ > Install app / Add to Home screen.
4. Open the installed DaySpark app.

## Important limitations
- User data is stored in this browser/device using localStorage. Clearing browser/site data can erase it. This starter has no cloud sync or account backup.
- The service worker caches the app for offline use after the first successful online visit.
- Reminder preferences are saved, and the browser can show notifications while the app is running. Reliable scheduled notifications while the app is closed require a push-notification backend and subscription service; that is not included here.
- This is a starter PWA, not a Play Store APK.
