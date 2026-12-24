# Traos Messenger

A responsive, real-time, one-to-one messaging app built with Vue 3, Vite and Firebase.

## Included features
- Create an account and sign in with email/password.
- Choose a display name and unique username during registration.
- Add friends by their exact username.
- Send and receive live one-to-one text messages.
- Responsive desktop and mobile layout.
- Firestore security rules for authenticated users and chat members.

## Requirements
- Node.js 20 or newer (recommended).
- A Google account to create a Firebase project.

## 1. Create and configure Firebase
1. Open https://console.firebase.google.com/ and create a project.
2. In **Build → Authentication → Get started → Sign-in method**, enable **Email/Password**.
3. In **Build → Firestore Database**, create a database.
4. In Project settings → General, register a **Web app** and copy its Firebase configuration.
5. In this project folder, duplicate `.env.example` and rename the copy to `.env`.
6. Paste the matching values after each `=` in `.env`. Keep the variable names unchanged.
7. In Firestore → Rules, paste the contents of `firestore.rules` and click **Publish**.

Example `.env` format (replace every example value with your own):
```env
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
```

## 2. Run it
Open a terminal in this folder and run:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

To make a production build:
```bash
npm run build
npm run preview
```

## 3. How friends connect
Each person creates their own account and chooses a username. Share usernames with friends. In the app, select **Add friend** and enter the exact username. Then open the conversation and send a message.

## Important notes
- This starter supports one-to-one text chat. It does not yet include group chats, image/file sharing, voice/video calls, push notifications, password reset UI, or end-to-end encryption.
- Firestore rules protect chat reads and writes by membership. User profile documents are readable to signed-in users so username search can work; do not store private information in profile fields.
- Firebase web configuration is intended to be used in browser apps. Never put Firebase Admin SDK credentials or service-account private keys in frontend code.
- Before inviting lots of people, test with two accounts and review the Firebase usage/billing limits and security rules.
