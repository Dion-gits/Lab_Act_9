# enola_navigation_app

A Flutter app with a social feed and a Cloudinary image upload page.

## Create a Cloudinary account

Cloudinary hosts images and provides URLs that can be used in posts. Follow these steps to configure the account for the image upload page:

1. Open [Cloudinary](https://cloudinary.com/) and choose **Sign up** (or **Get started for free**).
2. Enter your email and create a password, or choose one of the sign-in methods Cloudinary offers.
3. Complete any email verification or account setup prompts Cloudinary shows.
4. Sign in to the [Cloudinary Console](https://console.cloudinary.com/). The dashboard shows your **Cloud name** in the product environment details. Save it; it identifies your Cloudinary media space and appears in image delivery URLs.
5. Open **Settings → Upload → Upload presets** and create a preset named `student_image_upload`.
6. Set its signing mode to **Unsigned**, restrict allowed formats to `jpg,jpeg,png`, set the maximum file size to 5 MB, and save it. Menu labels may vary.
7. In `lib/image_upload_page.dart`, set `cloudName` to the Cloud name from your Console. The app uses the `student_image_upload` preset configured above.
8. Run the app in Chrome, sign in, open the Dashboard, and select **Upload Image**. Choose a JPG, JPEG, or PNG under 5 MB, then upload it. The page shows the uploaded image and its HTTPS URL.
9. To use the image in a social post, copy the URL, open **Social**, tap **+**, enter a caption, and paste the URL into **Image URL**.

### Keep credentials safe

Never put the API Secret in Flutter client code, a public repository, or a message. Client-side apps can be inspected by users. This page uses an unsigned preset and does not need the API Secret. Restrict the preset's formats and file size because unsigned uploads do not require a server-generated signature. Uploaded URLs are shown in the page but are not saved as upload history; adding them to Firestore is an optional extension.

For more detail, see Cloudinary's official guides to [finding credentials](https://cloudinary.com/documentation/developer_onboarding_faq_find_credentials) and [getting started](https://cloudinary.com/documentation/dev_kickstart_acct_setup).

## Flutter resources

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)
