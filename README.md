# Rentbook PWA

A mobile-friendly tenant manager for rent, meter readings, bills and partial payments. No build dependencies. Firebase Spark is the intended plan; no billing account, Cloud Functions, Storage uploads or SMS authentication are required.

## Try locally

Run `python3 -m http.server 8080` inside this folder and open http://localhost:8080. Do not open index.html directly. Firebase automatically initializes when the app starts. Until configuration and sign-in are complete, financial editing is disabled. Google sign-in persists on this browser until sign-out or browser data clearing.

## Current Firebase connection

Configured project: **rentbook-77a31 (Rentbook)**. Firestore Standard is in asia-south1 (Mumbai), with Google authentication and owner-only rules published. The application connects on startup and remembers login. Browser records were transferred into the owner account and verified after reload. GitHub Pages deployment remains outstanding; add the eventual GitHub Pages hostname to Authentication authorized domains.

## Reconfigure for another Firebase project

1. In Firebase Console, keep the project on **Spark**, without linking a billing account.
2. Add a Web app in Project settings. Copy its configuration into `firebase-config.js`. These public identifiers are not admin credentials. Never upload service-account keys.
3. Authentication → Sign-in method → enable Google.
4. Create Cloud Firestore in production mode. Choose a suitable location.
5. Authentication → Settings → Authorized domains → add `localhost` for testing and your `YOUR-USERNAME.github.io` domain for deployment.
6. Reload the app and sign in with Google. Firestore will initially deny access. Your UID appears in the error message and Settings. You can also get it from Authentication → Users.
7. Replace `REPLACE_WITH_OWNER_UID` in `firestore.rules` with this UID. Paste the full file into Firestore → Rules and publish. Do not use open/test-mode rules.
8. Reload. Only this UID can access your tenant records; other users are denied even if they sign in.

Earlier local records remain untouched and can be exported through Settings → Export earlier device records. Settings also provides a one-time transfer into an empty cloud account. It keeps the device records and saves all records in an atomic batch. New records are saved only to Firebase.

## GitHub Pages

Upload **the contents of this folder** to the root of your GitHub repository, including `.github/workflows/deploy.yml`. Under repository Settings → Pages → Source, select **GitHub Actions**. Push to `main` or run the workflow manually. The workflow publishes the static app at the URL shown in the deployment. All paths support repository subfolders.

No GitHub or Firebase deployment has been performed by this delivery.

## Use

1. Add tenants with room, monthly rent, unit rate, starting reading, move-in date and deposit.
2. Create a bill for a month, enter the current meter reading and due date. Previous reading is fetched automatically. Duplicate months and out-of-order bills are blocked.
3. Add full, partial or extra/advance payments. Payments settle the oldest unpaid charges for the tenant first. Excess is held as credit and automatically reduces future bills. Each monthly statement shows previous balance/credit, new charges and bill total; dashboard totals count new charges only so carry-forward is not duplicated. Existing payment receipts are preserved; adjusted paid amounts show their allocation across months.
4. Rent and unit-rate changes affect future bills only. To change occupants, mark the old tenant as moved out and add a new tenant with their starting reading. Existing bills remain intact.
5. Download JSON backups or bill CSVs in Settings. Print bills from Bills & payments using the browser's Save as PDF.
6. Install through the browser menu; iPhone uses Safari → Share → Add to Home Screen.

## Offline and limitations

The app shell works offline after its first successful load.  For Firebase offline data, enable **trusted-device cache** in Settings while online. Firestore then caches accessed records and queues writes until reconnection. First sign-in and first data fetch require internet. Without trusted-device caching, offline cloud records are not retained across reloads. Signing out does not erase persistent device caches; clear site data on shared devices.

Use one device/tab at a time when creating bills or recording payments. Concurrent writes from multiple devices are not transaction-protected; conflicting changes can overwrite each other. Offline work must sync before switching devices. This version does not include bill editing, meter replacement/reset, prorated rent, refunds, late fees, reminders or cloud-backup import. Archive tenants rather than deleting financial history. Stored records and exported backups contain personal information.

Free quota is subject to Firebase's current policies. This app cannot guarantee that a third-party plan stays free forever. Spark without a linked billing account avoids automatic usage billing; exceeding limits may interrupt access.

## Verification

Run `node --test tests.mjs` for calculations, invalid readings, chronological billing and partial-payment allocation. Firebase login, security rules and multi-device sync require your project configuration and must be tested after setup.

Official references: https://firebase.google.com/docs/web/setup and https://firebase.google.com/docs/firestore/manage-data/enable-offline
