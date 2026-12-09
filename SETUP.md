# CipherChat – Setup Guide

## 1. Create a Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/) and click **Add Project**.
2. Name it (e.g., `cipherchat`), disable Analytics if you want, then click **Create Project**.

## 2. Enable Authentication Methods

In your project → **Build → Authentication → Sign-in method**, enable:
- **Email/Password**
- **Google**
- **Anonymous** (required for Quick Demo accounts)

## 3. Create a Firestore Database

Go to **Build → Firestore Database → Create database**.
- Choose **production mode** (you'll apply the rules below).
- Pick a region close to your users.

## 4. Deploy Security Rules

Copy the contents of `firestore.rules` into **Firestore → Rules** tab and click **Publish**.

## 5. Create Firestore Indexes

Go to **Firestore → Indexes → Composite → Add index** (or use Firebase CLI):

```
Collection: conversations
  participants  (Array contains)
  lastAt        (Descending)
```

Or deploy with Firebase CLI:
```bash
npm install -g firebase-tools
firebase login
firebase init firestore
# copy firestore.indexes.json to your project
firebase deploy --only firestore:indexes
```

## 6. Get Your Firebase Config

**Project Settings → General → Your apps → Web app → Add app**.
Copy the `firebaseConfig` object shown. It looks like:

```js
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

## 7. Paste Config into index.html

Open `index.html` and find the section near the top of the `<script type="module">` block:

```js
/* ══ FIREBASE CONFIG ← Replace with your project ══ */
const firebaseConfig = {
  apiKey: "AIzaSyDEMO_REPLACE_WITH_YOUR_KEY",
  ...
};
```

Replace the placeholder values with your real config object.

## 8. Enable Google Sign-In Authorized Domains (Cloudflare Pages)

In **Authentication → Settings → Authorized domains**, add:
- `localhost` (already there by default)
- `your-project.pages.dev` ← your Cloudflare Pages subdomain
- Your custom domain if connected (e.g., `cipherchat.com` and `www.cipherchat.com`)

> **Why this matters**: Firebase Auth's `signInWithPopup` (Google) and redirect flows will silently
> fail with an `auth/unauthorized-domain` error if your Pages domain isn't listed here.

## 8b. Cloudflare Pages Deployment (GitHub)

Since you're deploying via GitHub → Cloudflare Pages:

1. Push `index.html`, `firestore.rules`, `firestore.indexes.json` to your GitHub repo.
2. In **Cloudflare Dashboard → Pages → your project → Settings → Builds & deployments**:
   - **Build command**: *(leave blank — it's a static single-file app)*
   - **Build output directory**: `/` (or `.`)
3. Every `git push` to your main branch auto-deploys.

### Environment Variables (optional but recommended)

Instead of hardcoding the Firebase config in `index.html`, you can inject it at build time.
Since this is a pure static file with no build step, the simplest approach is to keep the config
inline — it is **not a secret** (Firebase API keys are safe to expose; Firestore rules enforce access).

### Content Security Policy

Cloudflare may add a default CSP header. If Firebase Auth popup or Firestore connections are
blocked, add a `_headers` file to your repo root:

```
/*
  Content-Security-Policy: default-src 'self' 'unsafe-inline' 'unsafe-eval' https://*.googleapis.com https://*.firebaseio.com https://*.firebaseapp.com https://unpkg.com https://cdn.tailwindcss.com wss://*.firebaseio.com
```

### `_redirects` file (not needed for single-file apps)

Since there's only one `index.html` and no client-side routing, no redirect rules are needed.

## 9. Run the App

Open `index.html` directly in a browser (or serve it via any static file server):

```bash
# Using Python
python -m http.server 8080

# Using Node.js (npx)
npx serve .

# Or just double-click index.html in your browser
```

---

## Firestore Data Model

```
users/{uid}
  uid, username, displayName, email, createdAt

usernames/{username}
  uid                          ← reverse index for @username lookup

conversations/{chatId}         ← chatId = "uidA__uidB" (UIDs sorted)
  participants: [uid, uid]
  lastAt: Timestamp
  lastIv: string               ← IV of last message (for preview decryption)
  lastCt: string               ← ciphertext of last message

conversations/{chatId}/messages/{msgId}
  senderUid: string
  iv: string                   ← Base64 12-byte AES-GCM IV
  ciphertext: string           ← Base64 AES-256-GCM ciphertext
  sentAt: Timestamp
  status: "sent" | "delivered" | "read"
```

## Encryption Architecture

- **Algorithm**: AES-256-GCM via Web Crypto API
- **Key derivation**: PBKDF2 (SHA-256, 100 000 iterations, salt = `"cipherchat-salt-" + chatId`)
- **Input secret**: chat conversation ID (`uidA__uidB`) OR a custom shared passphrase
- **IV**: 12 random bytes, freshly generated per message
- **Payload stored in Firestore**: `{ iv: base64, ciphertext: base64 }`
- **Firebase / server never sees plaintext** — zero knowledge

## Features Summary

| Feature | Implementation |
|---|---|
| Email/Password auth | Firebase Auth |
| Google Sign-In | Firebase Auth + Popup |
| Anonymous/Demo | Firebase Anonymous Auth |
| @username uniqueness | Firestore `usernames/` collection lock |
| Privacy-first sidebar | Only shows conversations with ≥1 message |
| E2EE text | AES-256-GCM, PBKDF2, Web Crypto API |
| E2EE images | Canvas-compressed, base64, then encrypted |
| E2EE video/audio | base64 → encrypted, inline HTML5 players |
| Voice notes | MediaRecorder API → encrypt → send |
| Ciphertext inspector | Toggle raw IV + ciphertext view |
| Custom passphrase | Re-derives key, shows SHA-256 fingerprint |
| Delivery ticks | ✓ sent / ✓✓ delivered status updates |
| Lightbox | Full-screen image preview + download |
| Dark mode | Tailwind `darkMode: 'class'` toggle |
| Responsive | Collapsible mobile sidebar |
| Toast notifications | Non-blocking status toasts |
