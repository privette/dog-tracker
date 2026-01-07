# 🐕 Dog Health Tracker - Firebase Setup Guide

This guide walks you through deploying the Dog Health Tracker as a web app that syncs across all devices.

---

## Step 1: Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com)
2. Click **Add project**
3. Name it `dog-health-tracker` (or whatever you prefer)
4. **Disable** Google Analytics (not needed)
5. Click **Create project**
6. Wait for it to finish, then click **Continue**

---

## Step 2: Enable Firestore Database

1. In your Firebase project, click **Build** → **Firestore Database** in the left sidebar
2. Click **Create database**
3. Select **Start in test mode** (we'll use our own rules)
4. Choose a location close to you (e.g., `us-east1` for Virginia)
5. Click **Enable**

---

## Step 3: Get Your Firebase Config

1. Click the **gear icon** ⚙️ next to "Project Overview" → **Project settings**
2. Scroll down to "Your apps" section
3. Click the **</>** (Web) icon to add a web app
4. Name it `dog-tracker-web`
5. Check **"Also set up Firebase Hosting"**
6. Click **Register app**
7. You'll see a config object like this - **COPY IT**:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSyB.....................",
  authDomain: "dog-health-tracker-xxxxx.firebaseapp.com",
  projectId: "dog-health-tracker-xxxxx",
  storageBucket: "dog-health-tracker-xxxxx.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef123456"
};
```

8. Click **Continue to console**

---

## Step 4: Update the App with Your Config

1. Open `public/index.html` in a text editor
2. Find this section near the bottom (around line 470):

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  ...
};
```

3. **Replace it** with the config you copied from Firebase
4. Save the file

---

## Step 5: Install Firebase CLI

Open Terminal (Mac) or Command Prompt (Windows):

```bash
npm install -g firebase-tools
```

If you don't have Node.js, download it first from [nodejs.org](https://nodejs.org)

---

## Step 6: Deploy

In Terminal, navigate to your project folder and run:

```bash
cd dog-tracker-firebase
firebase login
firebase deploy
```

When prompted:
- Login with your Google account (same one you used for Firebase)
- It will deploy both hosting and Firestore rules

---

## Step 7: Access Your App

After deployment, you'll see:
```
✔ Hosting URL: https://dog-health-tracker-xxxxx.web.app
```

**That's your app URL!** Share it with family members.

---

## How It Works

- **First visit**: Each person enters their name (stored locally)
- **Medications**: Check off when given - shows who gave it and when
- **Bathroom**: Tap to log pee/poop with optional quality tracking
- **History**: View past days and export CSV for vet records
- **Real-time sync**: Changes appear instantly on all devices
- **Offline support**: Works without internet, syncs when back online

---

## Troubleshooting

### "Permission denied" errors
Run: `firebase deploy --only firestore:rules`

### App not loading data
- Check browser console (F12) for errors
- Verify your firebaseConfig is correct
- Make sure Firestore is enabled in Firebase Console

### Need to redeploy after changes
```bash
firebase deploy --only hosting
```

---

## Optional: Custom Domain

1. In Firebase Console → Hosting → **Add custom domain**
2. Enter your domain (e.g., `dogtracker.two17.co`)
3. Follow the DNS verification steps
4. Wait for SSL certificate (can take up to 24 hours)

---

## Security Note

This setup uses open access (no login required) which is perfect for family use on a private URL. If you want to add user authentication later, let me know and I can help set that up.

---

## File Structure

```
dog-tracker-firebase/
├── public/
│   └── index.html      ← The web app (edit Firebase config here)
├── firebase.json       ← Firebase hosting config
├── firestore.rules     ← Database security rules
└── firestore.indexes.json
```

---

Need help? Just ask!
