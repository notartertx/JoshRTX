PROJECT 2026 — FINAL TRANSMISSION (Ready to Deploy)

1. HOSTING
   Upload index.html to GitHub Pages, Netlify Drop, Vercel, or Firebase Hosting.
   Everything (HTML, CSS, JS, Firebase SDK, SFX) is self-contained inside index.html.

2. FIREBASE FIRESTORE RULES
   - Open Firebase Console -> project main-61404 -> Firestore Database -> Rules
   - Replace YOUR_ADMIN_EMAIL@gmail.com in firestore.rules with your Firebase Auth admin email
   - Paste and click Publish

3. ADMIN PANEL
   Open the site, click ADMIN (or press Ctrl+Shift+A), and sign in with your Firebase Auth account.
   From there you can edit, rename, seed, or delete both private coded letters and ??? codename notes.
   Changes sync to Firestore (transmissions, unaddressed, and settings/archive) across all devices.
