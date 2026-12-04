RAJA RADIO - FREE INTERNET / FM RADIO PWA  (Version 3 - corrected)
==================================================================

WHAT WAS FIXED IN VERSION 3
---------------------------
1. Stations could not be selected / played
   - The app depended on ONE directory server (de1). If it was slow or down, nothing loaded.
     Now it automatically falls back across 6 Radio-Browser mirrors.
   - Indian FM brands (92.7 Big FM, Radio Mirchi, Fever, Red FM, Radio City, Ishq...) are often
     not tagged with a language, so they never appeared in the Hindi/Bengali lists.
     New "Popular FM" tab (default) and "Kolkata" tab search these stations by name.
   - The search box previously filtered only the 100 stations already on screen.
     It now searches the whole directory (type 92.7, Mirchi, Fever, 98.3 ...).
     Quick-search chips added below the search box.
   - Playback now tries every stream address of a station (https version, resolved URL,
     original URL) before giving up, and supports HLS (.m3u8) streams through hls.js.
   - Tap anywhere on a station row to play; clicks are handled reliably after every refresh.

2. No option to install on mobile
   - manifest.webmanifest and the icons folder were missing from the package -> browser
     could not treat the site as an installable app. Both are now included
     (192 px, 512 px and maskable 512 px icons).
   - Service worker rewritten: one missing file no longer breaks installation.
   - "Install app" button is always visible. If Chrome offers the native prompt it opens it;
     otherwise it shows exact steps for Android, iPhone or desktop.
   - The app warns you if it is opened as a local file (file://) - installation is
     impossible in that case; it MUST be opened from an https:// website.

CONTENTS
--------
index.html              app interface
styles.css              design
app.js                  station search, playback, favourites, sleep timer, install logic
manifest.webmanifest    PWA install settings
service-worker.js       caches the app shell for offline reopening
icons/                  app icons (do not delete)

HOW TO PUT IT ON YOUR PHONE (free, about 5 minutes)
---------------------------------------------------
Option A - Netlify Drop (easiest, no account needed for a test)
  1. Extract the ZIP on a computer.
  2. Open https://app.netlify.com/drop in a browser.
  3. Drag the whole "raja-radio-pwa" folder onto the page.
  4. Netlify gives you an https:// link. Open that link in Chrome on your Android phone.
  5. Tap "+ Install app" (or Chrome menu ⋮ > Install app / Add to Home screen).

Option B - GitHub Pages
  1. Create a public repository and upload ALL files and the icons folder (keep the structure).
  2. Settings > Pages > Deploy from branch > main / root > Save.
  3. Open https://<your-username>.github.io/<repository-name>/ in Chrome on the phone.

iPhone: open the https link in Safari > Share > Add to Home Screen.

IMPORTANT
---------
- Do NOT open index.html directly from the phone's file manager, WhatsApp, e-mail or a ZIP viewer.
  Install works only from an https:// address opened in Chrome / Edge / Safari.
- After uploading a new version, open the site once and refresh so the new service worker loads.
- Internet is required for live radio. The service worker caches only the interface, not audio.
- Stations come from the public Radio-Browser community directory. A broadcaster may change or
  block its stream at any time; if one entry fails, try another entry with the same name.
- Some official FM streams (e.g. certain Mirchi / Fever channels) are available only in their own
  apps and may not be listed or may not allow browser playback - this is a broadcaster restriction.
- Background playback / lock-screen controls depend on Android and the browser.
- For personal use. Review broadcaster terms before public distribution.

PRIVACY
-------
- Favourites, volume and preferred directory server are stored only in your browser.
- Searches go to the Radio-Browser API. No account or login is required.
