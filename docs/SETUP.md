# Setup Guide

This public repository does not contain runnable private source code. Use it as a setup blueprint for the private implementation.

## Firebase Setup

1. Create a Firebase project.
2. Enable Authentication with Email/Password.
3. Create Realtime Database.
4. Create Firestore Database.
5. Enable Firebase Hosting if deploying the web dashboard.
6. Enable Cloud Functions if using server-side account management.
7. Copy your Firebase web config into the private web project.

## Required Configuration

Frontend config shape:

```js
const firebaseConfig = {
  apiKey: "YOUR_FIREBASE_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  databaseURL: "https://YOUR_PROJECT-default-rtdb.REGION.firebasedatabase.app",
  projectId: "YOUR_FIREBASE_PROJECT_ID",
  storageBucket: "YOUR_PROJECT.appspot.com",
  messagingSenderId: "YOUR_FIREBASE_SENDER_ID",
  appId: "YOUR_FIREBASE_APP_ID"
};
```

ESP32 config shape:

```cpp
#define WIFI_SSID "YOUR_WIFI_SSID"
#define WIFI_PASSWORD "YOUR_WIFI_PASSWORD"
#define FIREBASE_HOST "YOUR_PROJECT-default-rtdb.REGION.firebasedatabase.app"
```

## Local Private Development Checklist

- Keep `.env` and service accounts out of Git.
- Use Firebase emulator for web/backend testing where practical.
- Test dashboard with seeded `/sensor`, `/control`, and `/status` data.
- Flash ESP32 only after replacing placeholder credentials locally.
- Verify admin actions with a test Firebase project before production.

## Deployment Checklist

- Build web assets.
- Deploy Firebase Hosting.
- Deploy Firestore and Realtime Database rules.
- Deploy Cloud Functions.
- Create the admin user in Firebase Auth.
- Set admin custom claim or bootstrap admin profile.
- Test login, dashboard, device control, admin approval, and camera flow.
