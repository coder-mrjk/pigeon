<p align="center"><picture><source media="(max-width: 640px)" srcset="assets/banner-phone.svg"><img src="assets/banner.svg" width="100%" alt="PIGEON by KarthiX Labs. The first version, built with React in 2025."></picture></p>

<p align="center">
  <img src="https://img.shields.io/badge/this_version-2025,_kept_as_it_was-475569?style=for-the-badge&labelColor=07265f" alt="this version: 2025, kept as it was">
  <img src="https://img.shields.io/badge/new_PIGEON-online-0b6bd8?style=for-the-badge&labelColor=07265f" alt="new PIGEON: online">
  <img src="https://img.shields.io/badge/licence-MIT-5a3dff?style=for-the-badge&labelColor=07265f" alt="licence: MIT">
</p>

**You are looking at the beginning.** This is the first PIGEON, a chat app from November 2025. It has been built new since then, and that one is the PIGEON people use today.

<p align="center">
  <a href="https://ai-pigeon.web.app"><img src="assets/button-open.svg" height="48" alt="Open the new PIGEON"></a>
</p>

## Then and now

| | First PIGEON | PIGEON today |
|---|---|---|
| Where | This repository | [ai-pigeon.web.app](https://ai-pigeon.web.app) |
| Built with | React 19, Firebase | Flutter, Firebase |
| Code | Open, MIT licence | Not public |
| Status | Finished, no more updates | Online, gets updates |

## What the first one could do

- Sign in with email or Google
- Chats for two, and groups with names
- Change or delete your own messages
- Profile cards with a name and a short text
- A place for an AI helper that was planned but not built yet

## Run it yourself

You need Node.js 18 or newer and a Firebase project of your own with Authentication and Firestore.

```bash
git clone https://github.com/coder-mrjk/pigeon.git
cd pigeon
npm install
npm start
```

Then open `http://localhost:3000`.

<details>
<summary>Connect your own Firebase project</summary>

Put the values of your project into `src/firebase/firebase-config.js`:

```js
const firebaseConfig = {
  apiKey: "<API_KEY>",
  authDomain: "<PROJECT_ID>.firebaseapp.com",
  projectId: "<PROJECT_ID>",
  storageBucket: "<PROJECT_ID>.appspot.com",
  messagingSenderId: "<SENDER_ID>",
  appId: "<APP_ID>",
  measurementId: "<MEASUREMENT_ID>"
};
```

Create Firestore collections used by the app:

- `users`: profile docs keyed by Firebase UID (`displayName`, `bio`, `email`, `uid`).
- `chats`: each doc stores `members`, `isGroupChat`, optional `name`, and metadata.
- `chats/{chatId}/messages`: nested collection containing `text`, `uid`, `email`, `type`, timestamps, etc.

In Firebase, switch on signing in with email and with Google, and write rules so that people only reach their own profile and their own chats.

To put it online: `npm run build`, then `firebase deploy --only hosting` with your own project.

</details>

## About

PIGEON is made by [KarthiX Labs](https://github.com/KarthixLabs), a student-founded technology startup in Tamil Nadu, India, founded by [Jai Karthick T.S](https://github.com/coder-mrjk).

The code of this first version is shared under the [MIT licence](MIT%20License). The name and logo of PIGEON are not part of that.
