EQUIDOSE PRO v13.0 — SAMSUNG MOBILE GITHUB & PLAY STORE GUIDE
==============================================================

IMPORTANT NOTE ABOUT THE GITHUB MOBILE APP:
The official GitHub Android app lets you create a repository and download built APKs from the "Actions" tab,
but GitHub's mobile app hides the "Upload files" button! To upload files from your Samsung phone, open
https://github.com in Samsung Chrome (tap ⋮ -> "Desktop site" or open repo in a new tab so it stays in Chrome).

FASTEST WAY #1 — LIVE WEBAPK APP ON YOUR SAMSUNG IN 60 SECONDS (NO UNZIPPING):
1. Create a new repository on GitHub (e.g., equidose-pro).
2. In Samsung Chrome on your repo page, tap "Add file" -> "Upload files".
3. Upload index.html, manifest.json, sw.js, and PRIVACY_POLICY.html (or just Methadone_Converter.html renamed to index.html).
4. Go to Settings -> Pages -> Branch: main -> Save.
5. Open your https://<username>.github.io/equidose-pro/ link in Chrome and tap ⋮ -> Add to Home screen -> Install!

FASTEST WAY #2 — COMPILE NATIVE .APK & PLAY STORE .AAB FROM YOUR PHONE (ZERO FOLDER HASSLE):
1. In Samsung Chrome on your GitHub repo, tap "Add file" -> "Upload files" and upload EquiDose_Pro_Android_App.zip directly (no need to extract nested folders on your phone!).
2. Tap "Add file" -> "Create new file", type: .github/workflows/build.yml
3. In EquiDose Pro -> Settings -> tap "Copy Phone GitHub Workflow (.yml)", paste it into GitHub, and tap Commit!
4. Open the GitHub Mobile app -> Repositories -> equidose-pro -> Actions -> download EquiDose-Pro-Samsung-APK!

GOOGLE PLAY STORE PRODUCTION SIGNING (OPTIONAL — FOR PUBLIC STORE RELEASE):
1. Generate an upload keystore once (or let GitHub Actions generate one):
   keytool -genkey -v -keystore upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias equidose
2. Base64-encode upload-keystore.jks and add 4 Repository Secrets in GitHub:
   PLAY_KEYSTORE_BASE64, PLAY_KEYSTORE_PASSWORD, PLAY_KEY_ALIAS, PLAY_KEY_PASSWORD
3. GitHub Actions will sign EquiDose-Pro-PlayStore-AAB with your production upload key automatically!
4. Use https://<username>.github.io/equidose-pro/PRIVACY_POLICY.html as your Google Play Console Privacy Policy URL.
