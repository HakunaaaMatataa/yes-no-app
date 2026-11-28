YES / NO APP - ANDROID PROJECT

Get an APK without installing Android Studio:
1. Create a free account at github.com and make a new repository.
2. Upload everything in this folder (including the hidden ".github" folder) to it.
3. Open the repository's Actions tab -> "Build APK" -> Run workflow.
4. After about 5 minutes, open the finished run and download "yes-no-apk".
5. Unzip it, copy app-debug.apk to the phone and tap it to install
   (allow "Install unknown apps" when Android asks).

With Android Studio instead: run  npm install, npx cap add android, npx cap open android.
To change the app, edit the files in the www folder.
