# Print Tok

Mobile-first, TikTok-style 3D print discovery, queue, and preference-tuning PWA.

## 1. Deploy to GitHub Pages
1. Create a new GitHub repository (e.g. `print-tok`).
2. Push all files in this folder to the `main` branch.
3. In GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
4. Your app will be live at `https://<your-username>.github.io/print-tok/`.

## 2. Save to Your Phone (PWA)
- **iPhone (Safari):** Open your GitHub Pages URL → tap **Share** → **Add to Home Screen**.
- **Android (Chrome):** Open your GitHub Pages URL → tap **⋮** → **Install app** / **Add to Home screen**.

## 3. Connect Firebase (Optional Live Sync)
1. Create a project in [Firebase Console](https://console.firebase.google.com/) and enable **Firestore Database** + **Authentication**.
2. Register a Web App and paste your config into `firebase-config.js`.
3. Deploy `firestore.rules` to secure user `interactions`, `preferences`, and `printers`.
