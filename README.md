# LinkPuls

LinkPuls is an Android app project intended to explore offline phone-to-phone connectivity, screen sharing, gaming-control sharing, and calling.

> Project goals are not a guarantee that every feature is implemented. See the source code and test builds to confirm feature status.

## Repository contents

- `LinkPulse-Android-Project.zip`
- `linkpulse-offline-networking-app.zip`
- `.github/workflows/android-apk.yml` - GitHub Actions workflow that attempts to build debug APKs from Android Gradle projects found inside ZIP archives in the repository root.

## Build an APK with GitHub Actions

1. Upload an Android Studio project ZIP to the repository root.
2. Open the **Actions** tab.
3. Select **Build Android APK** and open the latest run.
4. If the run succeeds, download the `LinkPuls-debug-apks` artifact.
5. Extract the downloaded artifact ZIP and install the debug APK on an Android device.

The workflow expects each archive to contain a complete Gradle Android project, including `settings.gradle` or `settings.gradle.kts`. It runs `assembleDebug`. A ZIP that contains only an APK, source snippets, or an incomplete project will not build.

## Troubleshooting

- If the workflow says it cannot find Gradle settings, check the ZIP folder structure.
- If Gradle or Android Gradle Plugin versions are incompatible, update the workflow's Gradle/JDK setup to match the project.
- If the build fails, open the failed Actions run and inspect the first Gradle error.

## Security

Do not commit passwords, API keys, signing keystores, or access tokens. Keep private credentials in GitHub Actions secrets only when a build genuinely requires them. Debug APKs are for testing; use a properly configured release signing process for distribution.

## License

See [LICENSE](LICENSE).
