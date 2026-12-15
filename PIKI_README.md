# Piki — Local AI Phone Assistant (Kohr Group Ltd)

Piki is a local, open-source Android phone-control assistant branded for **Kohr Group Ltd** (built on MIT-licensed OpenPhoneUse) and designed to run on-device on a Samsung Galaxy S25 Ultra with **OlliteRT**.

## Included in This Kit
- `.github/workflows/build-piki.yml` — Cloud APK builder (no Android Studio needed).
- `app/src/main/res/mipmap-*/ic_launcher.png` & `ic_launcher_round.png` — Pre-sized Piki app icons for all Android densities.

## Quick Build (No Android Studio Needed)
1. Fork `https://github.com/joungminsung/OpenPhoneUse` as `piki-android`.
2. In `app/build.gradle.kts`, set `applicationId = "nz.co.kohrgroup.piki"` and `versionName = "1.0.0-kohr"`.
3. In `app/src/main/res/values/strings.xml`, change `app_name` to `Piki`.
4. Upload the `.github/` and `app/` folders from this ZIP into your fork.
5. Open the **Actions** tab on GitHub -> **Build Piki APK (Kohr Group Ltd)** -> **Run workflow** -> download `Piki-KohrGroup.apk`.
