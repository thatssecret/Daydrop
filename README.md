# DayDrop (com.day.drop)

Kotlin + Jetpack Compose + Firebase (project `daydrop-e179b`).

**Status:** this code has not been compiled or run on a device. The first GitHub Actions run is the first real build.

## 1. Upload to GitHub (works from a phone browser)
1. Create a **private** repository with a README.
2. **Add file > Upload files**, upload `DAYDROP_FINAL_PROJECT.zip`, commit.
3. **Code > Codespaces > Create codespace on main**. In its terminal:

       unzip -o DAYDROP_FINAL_PROJECT.zip && rm DAYDROP_FINAL_PROJECT.zip
       git add -A && git commit -m "Add DayDrop" && git push

Never upload the signing kit or the keystore.

## 2. Add signing secrets
**Settings > Secrets and variables > Actions > New repository secret**
- `KEYSTORE_BASE64`: the text in `KEYSTORE_BASE64.txt` (supplied separately; `base64 -w0 daydrop-release.jks`)
- `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`: from your signing credentials file

## 3. Download the APK
**Actions > Build APK > Run workflow**. When it turns green, open the run and download
`daydrop-release-apk` under **Artifacts**, unzip it and install the APK.

Use the **release** APK to test sign-in. The debug APK is signed with a temporary key that Firebase
does not know, so Google sign-in fails in it. The release APK shows **real ads: don't tap them**, and
add your phone as a test device in AdMob first.

If the run fails, open the red step and copy the first lines starting with `e:` or `What went wrong`.

## 4. Firebase Console
1. **Authentication > Sign-in method:** enable Google and Phone. Under Phone, set the SMS region policy to allow your countries.
2. **Project settings > Your apps:** add your SHA-1 and SHA-256 (in your credentials file). Then download a fresh `google-services.json` into `app/`.
3. **Firestore:** create the database (production mode).
4. **Upgrade to the Blaze plan** (needed for Storage, Cloud Functions and real SMS). Set a budget alert.
5. **Storage:** get started.

## 5. Deploy rules and notifications (in the Codespace)
    npm install -g firebase-tools
    firebase login --no-localhost
    (cd functions && npm install)
    firebase deploy

Until this is done the app cannot read or write data. On a first deploy, Firestore triggers can fail
while permissions are still being set up; wait a few minutes and deploy again.
The daily reminder is sent at 09:00 India time; change `timeZone` in `functions/index.js` if needed.

## 6. Still manual, especially before Google Play
- **Not built yet:** report and block users, content removal, in-app account deletion. Play requires these for apps like this.
- A privacy policy, the Data safety form, and an AdMob consent message (AdMob > Privacy & messaging).
- After enabling Play App Signing, add Play's SHA-1 and SHA-256 to Firebase.
- Consider Firebase App Check.
- Play needs an app bundle: `./gradlew :app:bundleRelease` (the workflow builds APKs only).

## How it behaves
- Chats are friends-only. Polls and challenges are visible to all signed-in users.
- The first person to finish a challenge is shown as the winner. Completion is self-reported.
- Chats show the latest 200 messages.
