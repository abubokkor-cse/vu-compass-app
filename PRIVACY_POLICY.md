# Privacy Policy

**VU Compass** — Last updated: March 1, 2026

VU Compass is a bus tracking app built for Varendra University. This page explains what data we collect and how we handle it.

---

## What we collect

**Account info** — your email, name, and role (student/driver/admin/teacher). These come from your login and are used to show you the right dashboard.

**Location** — GPS coordinates, only when you're actively sharing as a driver or volunteer. This includes background location if the app is minimized during a sharing session. We use this to show bus positions on the map for other users.

**Notification token** — a Firebase Cloud Messaging token so we can send you push notifications about schedule changes or announcements.

**Volunteer info** — if you volunteer to share a bus location, we store your department and batch alongside the GPS data so other students know who's sharing.

**CR directory info** — if you're listed as a Class Representative, your contact details are visible to students in your section.

---

## How we use it

Everything we collect is used to run the bus tracking service. That's it.

- Email and name → authentication and display
- GPS → showing bus locations on the map in real time
- FCM token → sending notifications
- Department/batch → labeling volunteer bus entries

We don't run ads, we don't do analytics profiling, and we don't sell or share your data with anyone outside the app.

---

## Where it's stored

All data lives on Firebase (Google Cloud):
- **Firebase Auth** handles login credentials
- **Cloud Firestore** stores user profiles, routes, schedules, and routines
- **Realtime Database** stores live bus locations — these get deleted when a trip or volunteer session ends

Everything goes over HTTPS. Firebase security rules control who can read and write what.

---

## Who can see your data

- **Other users** can see your bus location on the map while you're actively sharing
- **Admins** can view user accounts and bus activity through the admin dashboard
- **Google/Firebase** processes the data as our infrastructure provider ([Google Privacy Policy](https://policies.google.com/privacy))

Nobody else gets access.

---

## How long we keep it

- Account data stays as long as your account exists
- Live GPS data is removed when you stop sharing
- Notification tokens update every time you log in
- Routines and schedules stay until the university removes them

Want your account deleted? Contact the university administration.

---

## Permissions the app asks for

- **Location (fine + coarse)** — for bus tracking on the map
- **Background location** — so drivers/volunteers can keep sharing when the app isn't in the foreground
- **Notifications** — for schedule and announcement alerts
- **Internet** — to talk to Firebase
- **Foreground service** — to keep GPS tracking alive during trips
- **Wake lock / boot completed** — to keep the background service running reliably

Location permissions are requested at runtime. Background location is only used during active sharing — not collected passively.

---

## Kids

This app is for university students and staff. We don't target or knowingly collect data from anyone under 13.

---

## Changes

If we update this policy, we'll change the date at the top. Continuing to use the app means you're okay with the updated terms.

---

## Contact

Questions about your data or this policy:

VU Compass Development Team
Dept. of CSE, Varendra University
Rajshahi, Bangladesh
vu.compass.app@gmail.com
