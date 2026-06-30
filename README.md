# Javed Exclusive Tailoring — Android App

A complete React Native (Expo) mobile application for a luxury tailoring business, featuring a black/gold/ivory theme, Firebase cloud sync, customer & fabric photo uploads, PDF invoice generation, WhatsApp integration, and push notifications for trial/delivery dates.

---

## 1. Features

- **Dashboard** — revenue, active orders, upcoming deadlines, recent orders
- **Customers** — add/edit/search, photo upload, contact info, measurement & order history
- **Measurements** — per-garment measurement profiles linked to customers
- **Orders** — full order lifecycle (Received → Cutting → Stitching → Trial → Alteration → Ready → Delivered), fabric photo gallery, date pickers
- **Reports** — revenue breakdown, orders by status/garment, top customers
- **Settings** — notification toggle, Firebase sync status, support links
- **Bottom tab navigation** with a floating action button (FAB) for quick order creation
- **Firebase Firestore** — real-time cloud database for all data
- **Firebase Storage** — customer photos & fabric photo galleries
- **PDF Invoices** — generated on-device and shared via the OS share sheet
- **WhatsApp integration** — one-tap messages for order received, trial reminder, delivery reminder, and status updates
- **Push notifications** — local reminders fired the morning of trial and delivery dates

---

## 2. Project Structure

```
javed-exclusive/
├── App.js                          # Root entry point (fonts, splash, providers)
├── app.json                        # Expo app configuration
├── babel.config.js
├── package.json
├── firestore.rules                 # Firestore security rules (dev defaults)
├── storage.rules                   # Storage security rules (dev defaults)
├── assets/                         # Icons, splash image (add your own)
└── src/
    ├── theme/
    │   └── theme.js                 # Colors, status config, spacing, fonts
    ├── services/
    │   ├── firebase.js               # Firebase init — ADD YOUR CONFIG HERE
    │   ├── firestoreService.js       # CRUD + real-time subscriptions
    │   ├── imageUploadService.js     # Firebase Storage uploads
    │   ├── notificationService.js    # Local push notification scheduling
    │   ├── invoiceService.js         # PDF invoice generation
    │   ├── whatsappService.js        # WhatsApp deep-link messaging
    │   └── DataContext.js            # Global app state from Firestore
    ├── navigation/
    │   └── RootNavigator.js          # Bottom tabs + stacks + FAB
    ├── components/
    │   └── UI.js                     # Shared buttons, cards, inputs, pills
    └── screens/
        ├── DashboardScreen.js
        ├── CustomersScreen.js
        ├── CustomerDetailScreen.js
        ├── CustomerFormScreen.js
        ├── MeasurementsScreen.js
        ├── MeasurementFormScreen.js
        ├── OrdersScreen.js
        ├── OrderFormScreen.js
        ├── OrderDetailScreen.js
        ├── ReportsScreen.js
        └── SettingsScreen.js
```

---

## 3. Prerequisites

- Node.js 18+ and npm
- An Expo account (free) — https://expo.dev
- Android Studio (for emulator) OR a physical Android phone with the **Expo Go** app, OR use EAS Build for a real `.apk`/`.aab`
- A Firebase project (free Spark plan is enough to start)

---

## 4. Installation

```bash
# 1. Extract/clone the project, then install dependencies
cd javed-exclusive
npm install

# 2. Install the Expo CLI if you don't have it
npm install -g eas-cli

# 3. Start the development server
npx expo start
```

Then either:
- Press `a` to open in a connected Android emulator, or
- Scan the QR code with the **Expo Go** app on your Android phone.

---

## 5. Firebase Setup (required)

1. Go to [Firebase Console](https://console.firebase.google.com) → **Create a project**.
2. Inside your project: **Build → Firestore Database → Create database** (start in test mode for development).
3. **Build → Storage → Get started** (also test mode for development).
4. Go to **Project Settings → General → Your apps → Add app → Web app** (`</>`  icon). Register it (no need for Firebase Hosting).
5. Copy the `firebaseConfig` object Firebase gives you.
6. Open `src/services/firebase.js` in this project and paste your values:

```js
const firebaseConfig = {
  apiKey: 'YOUR_API_KEY',
  authDomain: 'YOUR_PROJECT.firebaseapp.com',
  projectId: 'YOUR_PROJECT_ID',
  storageBucket: 'YOUR_PROJECT.appspot.com',
  messagingSenderId: 'YOUR_SENDER_ID',
  appId: 'YOUR_APP_ID',
};
```

7. Before launching publicly, replace the test-mode rules with the ones in `firestore.rules` and `storage.rules` (or stricter ones using Firebase Authentication) — deploy them via the Firebase Console's Rules tab, or with the Firebase CLI:

```bash
npm install -g firebase-tools
firebase login
firebase init firestore storage   # select your project, accept default file paths
firebase deploy --only firestore:rules,storage:rules
```

The app will work immediately against the default test-mode rules, but **test mode rules expire after 30 days** and are insecure — lock them down before release.

---

## 6. WhatsApp Integration

No setup needed — the app uses `wa.me` / `whatsapp://send` deep links, which open the customer's chat directly in the WhatsApp app (or WhatsApp Web as a fallback) with a pre-filled message. WhatsApp must be installed on the device for the native deep link to work; otherwise it falls back to the web link.

---

## 7. Push Notifications

The app schedules **local notifications** (no server required) that fire at 9:00 AM on the order's trial date and delivery date. These are scheduled automatically whenever you create or edit an order.

For **remote** push notifications (e.g., triggered by another staff member's action, or scheduled server-side), you would additionally need:
- An Expo push token (`expo-notifications` already gives you `getExpoPushTokenAsync()`)
- A small backend or Firebase Cloud Function to send pushes via the [Expo Push API](https://docs.expo.dev/push-notifications/sending-notifications/)

This is not included by default since it requires a server component, but the client is ready for it.

---

## 8. PDF Invoice Generation

Invoices are generated entirely on-device using `expo-print`, styled with the shop's gold/black branding, and shared via `expo-sharing` (WhatsApp, email, Drive, print, etc. — whatever the user's share sheet offers).

---

## 9. Building a Real Android App (.apk / .aab)

This project uses **EAS Build** (Expo's cloud build service — free tier available):

```bash
# Login to your Expo account
eas login

# Configure the project (creates eas.json)
eas build:configure

# Build an installable APK for testing
eas build -p android --profile preview

# Build a production AAB for Google Play Store submission
eas build -p android --profile production
```

After configuring, update `app.json` → `extra.eas.projectId` with the project ID EAS generates.

### Recommended `eas.json` profiles
```json
{
  "build": {
    "preview": { "android": { "buildType": "apk" } },
    "production": { "android": { "buildType": "app-bundle" } }
  }
}
```

---

## 10. App Icons & Splash Screen

Replace these placeholder-referenced files with your real branded assets (1024×1024 icon, etc.) before building:
- `assets/icon.png`
- `assets/adaptive-icon.png`
- `assets/splash.png`
- `assets/notification-icon.png`

---

## 11. Customizing the Theme

All colors, spacing, and status definitions live in `src/theme/theme.js`. Update `COLORS.gold`, `COLORS.black`, etc. to adjust the brand palette globally.

---

## 12. Sample Data

This app ships with **no seed data** — it starts empty and relies entirely on Firestore. To quickly test, add a customer first (Customers tab → `+`), then add an order for that customer (Orders tab → `+` or the FAB).

---

## Support

For Anthropic/Claude product questions unrelated to this app, see https://docs.claude.com. This README covers only the Javed Exclusive Tailoring app itself.
