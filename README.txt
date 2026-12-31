PROJECT REBUILD 2027 — Android PWA
==================================

FILES
- index.html: app
- manifest.webmanifest: install metadata
- sw.js: offline cache
- icon.svg: app icon

IMPORTANT: This is a Progressive Web App (PWA), not an APK. To install it on Android,
host these files on an HTTPS static host (for example GitHub Pages or Netlify), then
open the HTTPS address in Chrome on your Tecno Pova 6 and choose Install app / Add to Home screen.

LOCAL TESTING
A PWA service worker generally requires HTTPS or localhost. Opening index.html as a file
will let you preview most UI, but install/offline caching will not work.

DATA & PRIVACY
- App entries are stored in browser localStorage on this device.
- Export a JSON backup from Settings regularly.
- Clearing Chrome site data can erase app data.
- No account or cloud sync is included.

REMINDERS — PLEASE READ
- Morning briefing defaults to 07:00; evening review defaults to 21:00.
- Prayer times are calculated on-device, using device location if granted; otherwise Jakarta coordinates.
- Default prayer calculation uses Fajr 20° and Isha 18° (Indonesia/Kemenag-style approximation).
- Browser notifications can be scheduled while the app is open. Android/Chrome may suspend or kill a PWA in the background,
  so this offline-only version CANNOT guarantee alarms at exact times when the app is closed or the phone is rebooted.
- For dependable prayer alarms, use a dedicated prayer-time app / Android Clock alarms as a companion. The PWA can still
  display calculated times and reminders while active.
- For accurate local prayer timetable, compare the calculated times with the official Kementerian Agama schedule for your
  city/coordinates; local mosque schedules can differ by a few minutes.

SUNDAY SETUP CHECKLIST
1. Host the folder contents on an HTTPS static host.
2. Open the hosted URL in Chrome on your Tecno Pova 6.
3. Allow notifications.
4. Tap Settings > Use device location and allow location permission.
5. Tap Settings > Enable notifications.
6. Set morning/evening times and prayer reminder lead time.
7. From Chrome menu choose Install app / Add to Home screen.
8. Open the installed app once each day so in-app scheduling can run.
9. Export a backup weekly.

Monday launch: open REBUILD, review missions, and start executing.
