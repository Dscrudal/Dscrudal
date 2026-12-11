DOU QI WORLD — BUILD APK USING ONLY YOUR ANDROID PHONE

This project is configured to lock the Android app into real landscape orientation.
The included GitHub Actions workflow builds the APK on GitHub's cloud runner, so Android
Studio or a Windows PC is not required.

1. Download and extract this ZIP on your phone.
2. Sign in to https://github.com/ and create a new repository. A name such as dou-qi-world is fine.
   You can keep it Private.
3. Open the new repository in Chrome. Use the + menu / Add file / Upload files.
   Upload the CONTENTS of the extracted DouQiWorld_Android folder (including the hidden
   .github folder and the app folder). If GitHub's mobile page hides upload options,
   enable Chrome's Desktop site.
4. Commit the uploaded files to the repository's main branch.
5. In the repository, open Actions. If GitHub asks, enable Actions.
6. Select "Build DOU QI WORLD APK" from the workflow list, tap Run workflow, then Run workflow again.
7. Wait for the run to finish successfully. Open the completed run and find Artifacts.
   Download "Dou-Qi-World-debug-apk".
8. Extract the downloaded artifact ZIP. Install app-debug.apk. If Android asks, allow
   Chrome or your file manager to install unknown apps, then retry installation.

NOTES
- This produces a debug APK for personal testing, not a signed Play Store release.
- The game loads Three.js from a CDN, so an internet connection is needed.
- The app requests landscape orientation at Android level and runs full-screen.
- Do not upload signing keys, passwords, or private credentials to the repository.
