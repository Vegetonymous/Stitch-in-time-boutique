# Stitch in Time Boutique — Web App (v3)

## What's Fixed in v3
- **Saves on Refresh:** Uses browser `localStorage` so test invoices, orders, measurements, and settings persist across page reloads.
- **Starts at Invoice #0001:** Clean sequential numbering starting from `#0001`.
- **Multi-Phone Cloud Sync (Optional & Free):** Paste a free Firebase Realtime Database `.json` URL in **Settings / Storage** to sync orders across phones automatically.

## Update on GitHub Pages
1. Upload `index.html` and `.nojekyll` to your `stitch-in-time-boutique` repository (replace existing files).
2. Commit changes and wait 1–2 minutes.
3. Refresh your GitHub Pages URL in Chrome on Android.

## Free Multi-Phone Sync Setup (Firebase Realtime Database)
1. Go to `console.firebase.google.com` and create a free project (Spark plan).
2. Open **Build -> Realtime Database -> Create Database** (start in test mode for personal use, or secure with your own secret).
3. Copy the database URL (e.g. `https://your-project-default-rtdb.firebaseio.com`), paste it into **Storage & Cloud Sync** inside the app, and tap **Save Sync URL** on each phone.
