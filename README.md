# Firebase Student CRUD

A React Native learning app that creates, lists, edits, and deletes sample student records in Cloud Firestore. It watches the `students` collection for updates and provides a form for a name, age, and course.

## Run the Android example

Use Node.js 22.11 or later, npm, and a React Native Android development environment.

1. Install the locked dependencies with `npm ci`.
2. Use a Firebase project you control. Register the Android app using the application ID in [`android/app/build.gradle`](android/app/build.gradle), then put that project's Android configuration at `android/app/google-services.json` locally.
3. Configure Firestore rules for your own isolated test environment. This sample does not implement end-user authentication, so do not deploy it on a database holding real student records or broadly open production access. Use fictional records only.
4. Start Metro with `npm start`. In a separate terminal, run `npm run android` with an emulator or device available.

The source tree includes native iOS scaffolding, but the checked-in Firebase configuration is Android-specific. Set up iOS separately before attempting the iOS script.

## Code and checks

- [`App.jsx`](App.jsx): Form validation, list updates, and Firestore operations.
- [`android/app/build.gradle`](android/app/build.gradle): Android configuration.
- [`package.json`](package.json): Build and development scripts.
- `npm run lint` runs ESLint; `npm test` runs Jest.
