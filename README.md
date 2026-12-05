# Pocket Ledger

PIN-locked pocket money tracker. Works offline. All data stays on the phone.

Folder layout
- `www/` is the whole app (HTML, fonts, PDF library, service worker, icons). Nothing loads from the internet.
- `.github/workflows/pages.yml` publishes `www/` as a website.
- `.github/workflows/apk.yml` builds an installable Android APK.

## Option A: install as an app from a website (about 10 minutes)

1. Create a new GitHub repo (for example `pocket-ledger`). Upload everything in this folder to it, keeping the folder structure. Branch name must be `main`.
2. Repo Settings > Pages > Build and deployment > Source: **GitHub Actions**.
3. Go to the Actions tab. When "Deploy web app" finishes, your link is `https://<your-username>.github.io/pocket-ledger/`.
4. Open that link in Chrome on your phone, menu > **Install app** (or Add to Home screen).

It opens full screen with its own icon and works with no internet.

## Option B: real APK, no Android Studio needed

1. Same repo as above. Go to Actions > **Build APK** > Run workflow.
2. When it finishes (about 5 to 10 minutes), open the run and download the `pocket-ledger-apk` artifact. Unzip it to get `app-debug.apk`.
3. Send the APK to your phone, tap it, allow "install unknown apps" for your file manager or browser.

This is a debug build, fine for personal use. Fingerprint unlock uses the phone's native prompt in the APK and the browser's own check in Option A.

## Things to know

- Data lives only on the phone. Clearing app storage erases it. Use Limits > Download backup now and then.
- If you change anything in `www/`, bump `V` in `www/sw.js` (for example `pocket-ledger-v2`) so phones pick up the update.
- The APK workflow has not been run by me. If it fails, open the failed step in the Actions log and send me the error.
- Custom APK icon (optional): put a 1024x1024 `icon.png` in an `assets/` folder and run `npx @capacitor/assets generate --android` before `cap sync`.
