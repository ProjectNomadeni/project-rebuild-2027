PROJECT REBUILD 2027 — MISSION MODE V2
=====================================

WHAT'S NEW
- Mission Control dashboard with less introductory text and clearer icon-led tasks.
- A simple day-by-day mission plan: career, fitness, and learning/personal actions.
- One rotating weekly improvement challenge.
- Personal alarm with editable time and label, repeat-daily option, and sound test.
- Existing progress is retained when replacing the website files on the same GitHub Pages address.

FILES
- index.html: app
- manifest.webmanifest: install metadata
- sw.js: offline cache (v2)
- icon.svg: app icon

DATA & PRIVACY
- App entries are stored in browser localStorage on this device.
- Updating the app files at the same website address should not erase local data.
- Export a JSON backup from Settings before major updates and regularly thereafter.
- Clearing Chrome site data can erase app data. No account or cloud sync is included.

ALARM LIMITATION — IMPORTANT
- The personal alarm uses a browser timer and sound while REBUILD is open and active.
- Android may suspend the app, stop its timer, or prevent sound when the app is backgrounded, closed, or the phone restarts.
- This version therefore cannot guarantee a dependable wake-up alarm. Use Android Clock for alarms that must ring reliably.
- Browser notifications are supplementary and are not a replacement for a native Android alarm.

PRAYER TIMES
- Prayer times are calculated on-device, using device location if granted; otherwise Jakarta coordinates.
- Default prayer calculation uses Fajr 20° and Isha 18° as a Kemenag-style approximation, not an official timetable.
- Compare with the official Kementerian Agama schedule or your local mosque timetable.

UPDATE THE EXISTING GITHUB PAGES SITE
1. On your Mac, download and extract this ZIP.
2. Open your GitHub repository: projectnomadeni/project-rebuild-2027.
3. Choose Add file > Upload files.
4. Upload and replace all five files at the repository root (index.html, manifest.webmanifest, sw.js, icon.svg, README.txt).
5. Commit changes to the main branch.
6. On your Tecno, close REBUILD completely, reopen it while online, and wait briefly for the updated service worker to refresh the app.
7. If the old screen remains, open the website in Chrome, refresh it, then reopen the installed app.

Monday launch: open REBUILD, review missions, and execute the first priority.
