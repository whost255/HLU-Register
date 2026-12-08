# Triovision HLU Register for Android

This Android app is a small WebView wrapper for the existing HLU Vacuum Infusion Register. It opens the Apps Script web app, so register records continue to be handled by Apps Script and saved in the same Google Spreadsheet. The APK requires an internet connection.

## Register URL

The project is preconfigured to open your deployed HLU Apps Script URL. If the deployment URL changes later, set a GitHub Actions repository variable named `HLU_REGISTER_URL` under **Settings → Secrets and variables → Actions → Variables**. That variable overrides the URL in `app/build.gradle`. The deployment address is not a password.

## Build the APK on GitHub

1. Create a new GitHub repository.
2. Upload all files and folders from this project to the repository root.
3. The supplied HLU URL is already set in the project; no URL variable is needed unless the deployment URL changes.
4. Open the **Actions** tab. If prompted, enable Actions for the repository.
5. Choose **Build HLU Register APK** and click **Run workflow**. A push to `main` also starts a build.
6. When the run completes, open it and download the `triovision-hlu-register-apk` artifact. It contains `app-debug.apk`.
7. Transfer the APK to an Android phone and install it. Android may ask you to allow installation from that download source.

## Apps Script access

The wrapper does not bypass Apps Script access settings. Configure the web app deployment so the intended users can open it. If Google sign-in is required, test that flow on the device; Google may restrict sign-in inside embedded WebViews. For a straightforward shop-floor deployment, an organization-approved access policy that works in the device's browser is needed.

## Project configuration

- Application name: Triovision HLU Register
- Package ID: `com.triovision.hlu`
- Android minimum: API 23
- APK type: debug-signed APK for internal installation
- GitHub workflow: `.github/workflows/build-apk.yml`

The debug APK is suitable for internal testing. Publishing on Google Play requires a separately signed release build and Play Console setup.
