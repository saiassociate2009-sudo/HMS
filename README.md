# Happy Hostel — Android App Project

This is a ready-to-build Android project for your Hostel Management System.
It wraps your `hostel_management.html` file in a native Android app shell
(using Capacitor), so it installs and launches like a normal app, with your
logo as the icon and a branded splash screen.

## What's already done for you
- ✅ Your HTML file is bundled into the app (loads instantly, no internet needed just to open the app)
- ✅ App name set to "Happy Hostel"
- ✅ App icon generated from your logo (all required sizes, square + round + adaptive)
- ✅ Branded splash/launch screen (pink background + your logo)
- ✅ Internet, camera, and storage permissions added (needed for Firebase login, document uploads, and photo capture)

## Important: this app still needs internet to actually work
Bundling the HTML only means the **app shell** opens instantly offline.
Your app depends on Firebase (sign-in, Firestore data, file storage) and
loads the Firebase SDK from Google's servers — so users still need an
internet connection to log in and sync data, exactly like the website does.

## Getting the .apk file — easiest method (no installs, free)

I can't compile the final `.apk` myself in my environment, but this project
includes a **GitHub Actions** workflow that builds it for you automatically
in the cloud — for free, with nothing to install. You just need a (free)
GitHub account.

### Steps:
1. Go to https://github.com and create a free account if you don't have one.
2. Create a new repository (click the **+** in the top right → **New repository**). Any name is fine, e.g. `happy-hostel-app`. Keep it **Public** (required for unlimited free build minutes) or Private (you still get some free minutes/month). Do NOT check "Add a README file" — leave it empty.
3. On your computer, unzip this project folder. **Delete the `node_modules` folder** before uploading — it's not needed (GitHub will install it automatically) and has too many small files for the web uploader.
4. On the new repo's page, click **"uploading an existing file"**.
   - GitHub's web uploader only accepts files dragged in one level at a time, not a single parent folder. The simplest way: open the unzipped `HappyHostelApp` folder, select **everything inside it** (www, android, .github, package.json, capacitor.config.json, README.md, .gitignore — select all and drag them all in together), and drop them onto the upload page. This preserves the folder structure correctly as long as you drag the folders themselves (e.g. drag the whole `android` folder icon, not its contents one by one).
   - Click **Commit changes**.
5. Click the **Actions** tab at the top of your repository.
6. You'll see a workflow called **"Build Android APK"** running automatically (it starts as soon as you upload). If it doesn't start, click **"Build Android APK"** on the left, then **"Run workflow"**.
7. Wait 3–5 minutes for it to finish (green checkmark ✅).
8. Click on the finished run → scroll down to **"Artifacts"** → download **HappyHostel-debug-apk**. That's a zip containing your `.apk` file.
9. Unzip it, copy `app-debug.apk` to your phone, and install it (you may need to allow "install unknown apps" the first time).

That's it — no Android Studio, no SDK installs, nothing on your own machine.

### Updating the app later
If you change `www/index.html` and upload the new version to the same GitHub
repo, the Actions workflow re-runs automatically and builds a fresh APK for
you the same way.

---

## Alternative method — Android Studio (if you'd rather build locally)

### Steps:
1. Install **Android Studio** if you don't have it.
2. Unzip this project folder anywhere on your computer.
3. Open a terminal/command prompt in the unzipped project folder and run:
   ```
   npm install
   npx cap sync android
   ```
   (This installs the small set of packages needed and copies your HTML into the Android project. You only need internet for this one step — Android Studio handles everything after.)
4. Open Android Studio → **Open** → select the `android` folder inside this project.
5. Wait for Android Studio to finish "Gradle Sync" (first time may take a few minutes — it downloads some files automatically).
6. Once sync finishes, go to the menu: **Build → Build Bundle(s) / APK(s) → Build APK(s)**
7. When it finishes, click the **"locate"** link in the popup notification — that's your `.apk` file.
8. Copy that `.apk` to your phone and install it (you may need to allow
   "install unknown apps" in your phone's settings the first time).

### If you want to update the app later (e.g. after editing the HTML file)
1. Replace the file at `www/index.html` with your updated HTML.
2. Open a terminal in this project folder and run:
   ```
   npm install
   npx cap sync android
   ```
3. Re-open the project in Android Studio and build the APK again (step 5-6 above).

### Publishing to the Play Store (optional, later)
The build above produces a **debug APK**, good for installing directly on
your own/your hostel's phones. If you ever want to publish this on the
Google Play Store, you'd need to build a signed **release** APK/AAB instead
— Android Studio has a wizard for this under **Build → Generate Signed Bundle / APK**.
That requires creating a signing key, which Android Studio will walk you through.

## Project structure
```
HappyHostelApp/
├── www/index.html        ← your bundled hostel management app
├── android/               ← the native Android project (open this in Android Studio)
├── capacitor.config.json  ← app name, package ID, settings
└── package.json
```

## App details
- App name: Happy Hostel
- Package ID: com.happyhostel.app
- Min Android version supported: Android 5.1 (covers virtually all active devices)
