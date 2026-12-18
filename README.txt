MY GLOW-UP CHECKLIST — SETUP

This is a personal installable web app (PWA). It is designed around your routine:
- Weekday schedule: wake at 6:00 AM, college 8:20 AM–3:20 PM, study 5:30–7:00 PM,
  snack 4:45 PM, dinner 7:45 PM, short revision 9:00–9:30 PM.
- Sunday has a separate self-care, study and personal-project routine.
- Checkmarks and progress are saved in this browser on this device.
- A new date starts with a fresh checklist.

IMPORTANT:
To install it on an Android home screen as an app, the files must be hosted over HTTPS.
The easiest free option is GitHub Pages.

GITHUB PAGES QUICK SETUP:
1. Download and unzip this folder.
2. Create a new GitHub repository (for example: my-glow-up-checklist).
3. Upload all four app files plus this README to the repository's root:
   index.html, manifest.webmanifest, sw.js, icon.svg, README.txt.
4. In the repository, open Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Select the main branch and /(root), then Save.
7. Wait for GitHub Pages to publish the site. Open the published HTTPS URL in Chrome on Android.
8. In Chrome, tap ⋮ > Add to Home screen (or Install app, if shown).

PRIVACY:
No login, analytics, server database, or external libraries are used. Checklist state is
stored in localStorage on the device/browser where you use it. Clearing browser site data
will clear saved checkmarks. The app can work offline after its first successful load.
