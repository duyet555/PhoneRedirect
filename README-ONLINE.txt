PHONE REDIRECT - BUILD APK ONLINE

No Android Studio or Android SDK is needed on your PC.

1) Create a GitHub repository.
2) Upload PhoneRedirect-Android-Project.zip to the repository root.
3) In GitHub choose Add file > Create new file.
4) Set the filename to: .github/workflows/build-apk.yml
5) Paste the workflow YAML supplied in the ChatGPT instructions and commit it.
6) Open Actions > Build PhoneRedirect APK > Run workflow.
7) Open the completed run and download the artifact named PhoneRedirect-debug-apk.
8) Extract that downloaded ZIP; it contains app-debug.apk.

The hosted GitHub runner downloads Android SDK build components, not an Android emulator. No SDK is installed on your company PC.

The app itself is not yet tested on a real phone. Android 10+ and the system Call Redirection role are required. Test only with numbers you control and check possible carrier charges.
