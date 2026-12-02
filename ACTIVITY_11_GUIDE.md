# Activity Guide Questions

## How does Firebase Authentication differ from DemoAuth?

Firebase Authentication creates and verifies real email/password accounts and persists signed-in sessions through Firebase. `DemoAuth` only kept one username and password in static in-memory variables, so it was not a real account system and its data disappeared when the app restarted.

## Why is a UID used to organize records?

Firebase assigns each account a unique UID that remains stable even if the user changes their email address. The app stores records below `users/{uid}`, so each account has a separate data path.

## What is the purpose of AuthGate?

`AuthGate` listens to Firebase's authentication state stream and chooses which screen to show. It displays Login for signed-out or anonymous sessions and creates a fresh `MainScreen` for each signed-in account.

## How do Firestore rules separate the records of different accounts?

The rules compare the authenticated user's UID with the `{userId}` in the requested document path and reject anonymous sessions. A user can read or change records only under their own UID path, so Account A cannot access Account B's student or upload records.

## Why are the image file and its metadata stored in different services?

Cloudinary stores and delivers the image file, while Firestore stores a small record containing its URL, Cloudinary public ID, timestamp, and owning UID. This keeps large media out of the database and makes account-scoped metadata easy to query.
