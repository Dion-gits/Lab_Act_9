# enola_navigation_app

A Flutter app with Firebase email/password authentication, per-user student records, Cloudinary image uploads, and an in-memory social feed.

## Firebase setup

1. In Firebase Console, ensure **Authentication → Sign-in method → Email/Password** is enabled.
2. Confirm Firestore is enabled for the Firebase project configured in `lib/firebase_options.dart`.
3. Publish the security rules in `firestore.rules`. If Firebase CLI is installed and logged in for this project, run:

   ```sh
   firebase deploy --only firestore:rules --project enola-student-app
   ```

The rules allow signed-in, non-anonymous users to access only their own `users/{uid}/students` and `users/{uid}/uploads` records. Student documents are restricted to `name` and `course`; upload documents are restricted to the Cloudinary URL, public ID, and server timestamp.

Records created in earlier anonymous sessions remain under those old UIDs; this activity does not migrate them to email/password accounts.

## Cloudinary setup

1. Open [Cloudinary Console](https://console.cloudinary.com/) and copy the **Cloud name** from the Dashboard.
2. Open **Settings → Upload → Upload presets** and create `student_image_upload` if it does not already exist.
3. Set the preset signing mode to **Unsigned**, allow `jpg,jpeg,png`, and set the maximum file size to 5 MB.
4. Put your Cloud name in `lib/image_upload_page.dart`. Never put the Cloudinary API Secret in Flutter client code.

The upload page sends the selected image to Cloudinary, then saves its HTTPS URL, public ID, and creation time under the signed-in account's UID in Firestore. If saving the Firestore record fails, check the database before retrying because the image may already be in Cloudinary.

## Run the app

```sh
flutter pub get
flutter run -d chrome
```

Register or sign in with an email/password account. The Dashboard has the student record and image upload pages. The Profile tab shows the signed-in email and UID and includes Logout. Social posts remain in memory and reset when the app session is recreated.
