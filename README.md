# Cooker Shitti / Whistle Counter & Loud Siren

This package gives you **two free ways** to publish and install your Cooker Shitti app on Android without paying any store fees.

---

## Option 1: Free Installable Web App (PWA) via GitHub Pages (Fastest — 5 mins)

1. Create a free GitHub account and a new public repository (e.g. `cooker-shitti`).
2. Upload **all files inside the `www/` folder** (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) to the root of your repository (or keep them in `www/` and set Pages accordingly).
3. Go to **Settings > Pages**, set Source to **Deploy from a branch** (`main`, `/ (root)`), and click **Save**.
4. Open your `https://<username>.github.io/<repo>/` URL in **Android Chrome**, tap the menu (**⋮**), and tap **Install app** (or **Add to Home Screen**).

---

## Option 2: Free Android `.apk` Built Automatically on GitHub (No Android Studio Needed)

1. Upload the **entire contents of this zip** (including `.github/workflows/build-apk.yml`, `package.json`, `capacitor.config.json`, and `www/`) to a new GitHub repository.
2. Go to the **Actions** tab in your GitHub repository.
3. Click **Build Android APK** (it runs automatically on push, or click **Run workflow**).
4. Once finished (~3 minutes), download **`cooker-shitti-counter-apk`** from the workflow **Artifacts** section.
5. Install the `.apk` directly on your Android phone, or sign it in Android Studio to upload for free to **PhonePe Indus Appstore**, **Amazon Appstore**, or **Samsung Galaxy Store**.
