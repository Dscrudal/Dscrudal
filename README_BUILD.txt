DOU QI WORLD — ANDROID LANDSCAPE PROJECT

This project wraps your supplied Dou Qi World HTML game in an Android WebView.

LANDSCAPE BEHAVIOUR
- Android Activity is locked to landscape in AndroidManifest.xml.
- It also requests landscape orientation when the app starts.
- The app uses immersive full-screen mode and hides the Android navigation/status bars.
- You do not need to tilt the phone manually; Android rotates the app window to landscape.

BUILD AN APK (Android Studio)
1. Extract this ZIP.
2. Install Android Studio on a Windows/Mac/Linux computer.
3. Open the extracted DouQiWorld folder in Android Studio.
4. Allow Gradle sync and install the Android SDK Platform 35 if prompted.
5. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
6. When complete, use the APK link shown by Android Studio. The debug APK is normally:
   app/build/outputs/apk/debug/app-debug.apk

IMPORTANT
- This is the Android project source, not a compiled APK.
- The game loads Three.js from its existing HTTPS CDN address, so the first launch needs internet.
- Game progress uses WebView local storage on the device.
- Keep the original HTML in app/src/main/assets/index.html if you later update the game.
