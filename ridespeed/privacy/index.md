---
title: RideSpeed Privacy Policy
permalink: /ridespeed/privacy/
---
## RideSpeed Privacy Policy

Effective: 30 December 2026  
App: RideSpeed for iPhone and Android (com.v2kapps.motometer) by Kraig Wastlund.  
Contact: [v2kapps@gmail.com](mailto:v2kapps@gmail.com?subject=RideSpeed%20privacy)

**The short version:** RideSpeed has no ads, no tracking and no third-party analytics. You can use
the speedometer, map, and private rides and points of interest without verifying a phone number.
If you verify a phone number so you can post or share, Firebase keeps that number on your account.
You can delete your account in the app. Crash reports are collected in released versions and can't
be switched off in the app. Your location is used on your phone and leaves it only in the cases
below.

### What stays on your device
Your settings, the rider name and favorite color you choose, private points of interest and their
photos, and saved rides (the route and, on a Premium ride, any temperatures recorded with it) are
stored on your device only. Deleting the app deletes them. Signing out does not.

### Location
RideSpeed uses your location on the device to show your speed and position on the map, and to record
a ride you start. Recording continues with the screen off or the app in the background until you
stop it. On Android, a notification shows while a ride is recording. Location leaves your device
only in these cases:

- **Weather (Premium):** the app sends your current location to Apple WeatherKit for the current
  conditions, on both iPhone and Android.
- **Speed limits (Premium):** the app downloads a speed-limit tile for the area you're in from
  Firebase Storage (Google). If that tile isn't available, it asks a public OpenStreetMap Overpass
  server for roads in the same area (a tile about 5 km across). Those requests reveal an
  approximate area, not your exact position.
- **Posting a public point of interest** (Premium, with a verified phone): the point's location is
  saved to Firestore.
- **Publishing a ride for other riders** (Premium, with a verified phone): the route is saved to
  Firestore.
- **Viewing other riders' points and rides (Premium):** the app asks Firestore for points and
  rides in the map area you're viewing.
- **The map:** the app loads map tiles for the area you're viewing. On iPhone the map is Apple Maps,
  which also loads place information if you leave Apple Places on. On Android the map comes from
  OpenFreeMap, using OpenStreetMap data.

### Speed-limit data
Road speed limits come from OpenStreetMap and are used under the
[Open Database Licence (ODbL)](https://www.openstreetmap.org/copyright). Settings > About includes
the credit © OpenStreetMap contributors.

If you add a speed limit for a road (Premium, with a verified phone), RideSpeed stores it under your
account: the road's OpenStreetMap id and name, the limit you entered, the area tile you were in, and
the time you saved it. Only you can read that record in the app. A suggestion for the road, with the
agreed limit and how many riders have a value but no account ids, is built only when at least two
riders agree. Other riders see it only if they turn on Settings > Adopt user suggested speed limits
(off by default).

### Account and phone number
When you open RideSpeed, it signs you in anonymously with Firebase Authentication (an account id,
with no name or phone). Verifying a US phone number with an SMS code lets you post points of
interest, vote, report, and publish rides. Firebase stores the verified phone number on your
account. Signing out starts a new anonymous account. It doesn't delete the old one: your public
posts remain, and they show as yours again if you verify the same number. To remove the account, use
Delete Account (see below).

If you block another rider, your blocked list is saved under your account.

If I give you complimentary Premium, I store your phone number or account id in a list the app checks.

### Public points of interest and photos
If you post a point of interest for other riders, RideSpeed saves its name, type, description,
location, optional website, hours and season, and any photos you attach, under your account id.
Photos you pick are stored in Firebase Storage. Other Premium riders can see live points and their
photos. You can edit or delete your own posts. Votes and reports you make are stored under your
account id. Private points of interest, and their photos, stay on your device unless you choose to
share one.

### Published rides
Saved rides stay on your device. If you publish a ride for other riders, RideSpeed uploads the
name, description and route to Firestore under your account id. You can delete a ride you
published. Other Premium riders can see live published rides.

### Crash reports and diagnostics
RideSpeed uses Google's Firebase Crashlytics to find and fix crashes. There is no setting in the app
to turn crash reports off. When the app crashes, or something goes wrong, it sends:

- the crash details (technical stack traces and app state), your device model, iOS or Android
  version, and app version,
- recent app log lines, with emails and secrets removed,
- session information such as how long the app was in the background and the network type, and the
  technical identifiers Firebase creates for an install (a Firebase installation ID).

On iPhone, crash reports also carry your Firebase account id (not your phone number or name), so they
are linked to your account. On Android they don't carry your account id.

This is used only to fix bugs and keep RideSpeed running well. Google processes it for me under
Firebase's terms (see [Firebase privacy and security](https://firebase.google.com/support/privacy)).
Firebase Crashlytics keeps crash reports for 90 days, then deletes them.

### Keeping the feedback service safe
To help stop abuse, RideSpeed uses Firebase App Check to confirm that feedback comes from the real
RideSpeed app. It asks Apple (App Attest or DeviceCheck) on iPhone, or Google (Play Integrity) on
Android, and sends the confirmation to Firebase.

### Feedback you send
**Settings > About > Send Feedback** sends what you type, plus your device model, iOS or Android
version, app version, which kind of build you have, and recent app log lines. On iPhone you can also
attach a screenshot. RideSpeed tries to remove email addresses and secrets from the message and
logs, but please don't include personal information.

Feedback goes through a Firebase Cloud Function (Google receives the request, including its IP
address, while it handles it) and is stored as a private GitHub issue that only the RideSpeed
developers can read. I keep feedback as long as it helps improve RideSpeed. Screenshots are stored
privately and deleted after 90 days.

**Your email address is optional.** If you enter one, it's used only for updates about that feedback:

- You first get one email asking you to confirm. The link expires after 48 hours. You get no updates
  unless you confirm.
- Your address is stored in Firestore, separately from your feedback. It isn't added to the GitHub
  issue. The emails are sent by a service called Resend, which receives your address to deliver them.
- Your address is deleted when the feedback is closed or when you unsubscribe. Every email has an
  unsubscribe link. After you unsubscribe, I keep only a scrambled code (a hash) of the address, so
  it isn't emailed again.

### Purchases
Premium is an auto-renewing subscription, bought and managed through Apple on iPhone or Google Play on
Android. The app never receives your payment details. It asks Apple or Google on your device whether
Premium is active.

### Deleting your account
In the app, go to **Settings > Rider > Delete Account** (on iPhone, this needs RideSpeed 2.1.2 or
later). If you can't use the app or have an earlier version, follow the steps on the [account deletion page](/ridespeed/delete-account/).

Deleting your account removes your verified phone number, your account id, the speed limits you
added, your blocked list, the photos you posted, your published rides, and your votes and reports. It
also deletes the public points of interest you posted that no other rider has contributed to.

**Points of interest that other riders have contributed to, such as by adding a photo or voting, stay
in RideSpeed.** The point itself
(its name, type, description, location and other details) and what other riders added to it remain,
with no name, account id or other link to you. Your own photos, votes and reports are removed from
it. If you don't want a point to stay, delete it in the app before you delete your account.

Crash reports are deleted automatically after 90 days. Private rides and points of interest stay on
your device until you delete them or the app. Deleting your account doesn't cancel Premium. Cancel it
in your Apple or Google Play subscription settings.

### Tracking and advertising
RideSpeed doesn't track you across other companies' apps or websites, doesn't use the advertising
identifier, and shows no ads. Your data isn't sold or shared for advertising.

### Who receives data
- **Google:** Firebase Authentication, Firestore, Storage, Crashlytics, App Check and Cloud Functions,
  plus Play Integrity and Google Play purchases on Android.
- **Apple:** WeatherKit, plus Maps, App Attest or DeviceCheck, and purchases on iPhone.
- **OpenFreeMap:** map tiles on Android.
- **OpenStreetMap Overpass servers:** the backup source for speed limits.
- **GitHub:** private storage of feedback, and hosting for this page.
- **Resend:** delivery of feedback emails, if you give an address.

Other Premium riders can see the points and rides you choose to share.

### Children
RideSpeed isn't directed at children under 13 and doesn't knowingly collect personal information
from them.

### Your choices
You can delete a public point of interest or a published ride in the app, delete your account, or
delete the app to remove everything stored on your device. To ask about your data, or to have crash
reports or feedback deleted, email me at the address above.

Residents of the EU, UK, California and other regions with privacy laws have the rights those laws
give (access, deletion, correction). Email me and I'll act on it.

### Changes
If this policy changes, I'll update this page and its date. Material changes will also be noted in
the app's release notes.
