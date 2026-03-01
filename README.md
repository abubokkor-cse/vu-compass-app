# VU Compass

A campus bus tracking app for Varendra University — built with Flutter and Firebase.

One APK handles four roles: Admin, Driver, Student, and Teacher. Drivers share their GPS in real time so students can see where buses are. When a driver doesn't have a smartphone, any student can volunteer to share the bus location instead.

<p align="center">
  <img src="assets/images/featured_image.png" alt="VU Compass" width="700"/>
</p>

---

## Demo

<p align="center">
  <a href="https://youtube.com/shorts/JFglJfFoaqM?si=4YMgL067zZdprfPj">
    <img src="https://img.youtube.com/vi/JFglJfFoaqM/maxresdefault.jpg" alt="VU Compass Demo" width="300"/>
  </a>
  <br/>
  <em>Tap to watch on YouTube</em>
</p>

---

## Screenshots

<table>
  <tr>
    <td><img src="assets/images/spalashscreen.jpg" alt="Splash Screen" width="180"/></td>
    <td><img src="assets/images/BusTracking.jpeg" alt="Bus Tracking" width="180"/></td>
    <td><img src="assets/images/RoutineTab.jpg" alt="Routine Tab" width="180"/></td>
    <td><img src="assets/images/activebusonrouteonmap.png" alt="Active Bus on Map" width="180"/></td>
  </tr>
</table>

---

## What it does

**Admin** — draw routes on a map, manage buses and users, send notifications, set up schedules and class routines.

**Driver** — start a trip and the app tracks your location in real time, even in the background. Location goes to Firebase so students can see you on the map.

**Student** — see active buses on a live map with ETA, browse routes and schedules, check your class routine, look up CR contacts and teacher info. If no driver is sharing, you can volunteer to share the bus location yourself.

**Teacher** — view your personal class routine.

### Bus Volunteer system

This was the main problem we wanted to solve. Most university bus drivers in Bangladesh don't use smartphones, so we can't rely on them for GPS. With the volunteer system:

- A student on the bus taps "Share Location", picks the bus type and their stop
- The app checks if someone else (driver or another volunteer) is already sharing for that bus within 100m — avoids duplicates
- Sharing works in foreground and background, same as drivers
- Other students see volunteer-shared buses right alongside driver buses

### Other features

- **Live map** with OpenStreetMap (free, no API key)
- **Background tracking** keeps working when app is closed
- **Class routine** from Firestore, per section for students, per teacher for faculty
- **CR & Teacher directory** — searchable contacts
- **Push notifications** via FCM
- **In-app update** checker for new APK versions

---

## Tech stack

- **Flutter** (Dart) — cross-platform UI
- **Firebase Auth** — email/password login
- **Cloud Firestore** — users, routes, buses, schedules, routines
- **Firebase Realtime Database** — live GPS locations
- **Firebase Cloud Messaging** — push notifications
- **Cloud Functions** — server-side logic
- **flutter_map + OpenStreetMap** — maps without API keys
- **Geolocator** — GPS access
- **flutter_background_service** — background location tracking
- **Provider** — state management
- Android minSdk 23, targetSdk 35

---

## Project structure

```
lib/
├── main.dart
├── screens/
│   ├── auth/
│   │   └── login.dart
│   ├── admin/
│   │   ├── admin_dashboard.dart
│   │   ├── admin_live_map.dart
│   │   ├── create_route.dart
│   │   ├── manage_buses.dart
│   │   ├── manage_users.dart
│   │   ├── manage_schedule.dart
│   │   ├── routine_sources_screen.dart
│   │   └── send_notification.dart
│   ├── driver/
│   │   ├── driver_home.dart
│   │   └── driver_trip.dart
│   ├── student/
│   │   ├── student_home.dart
│   │   ├── student_main.dart
│   │   ├── student_map.dart
│   │   ├── student_notifications.dart
│   │   ├── student_routine.dart
│   │   ├── routine_tab.dart
│   │   ├── browse_routes.dart
│   │   ├── view_schedule.dart
│   │   ├── cr_directory_screen.dart
│   │   ├── teacher_directory_screen.dart
│   │   └── teacher_routine.dart
│   ├── teacher/
│   │   ├── teacher_main.dart
│   │   └── teacher_routine_tab.dart
│   └── common/
│       └── developer_info.dart
├── services/
│   ├── auth_service.dart
│   ├── route_service.dart
│   ├── location_service.dart
│   ├── notification_service.dart
│   ├── driver_background_service.dart
│   ├── volunteer_service.dart
│   ├── volunteer_background_service.dart
│   ├── volunteer_stats_service.dart
│   ├── routine_service.dart
│   ├── cr_service.dart
│   └── update_service.dart
└── utils/
    ├── constants.dart
    └── widgets.dart
```

---

## Getting started

**You need:** Flutter 3.x (stable), Android SDK (API 23+), a Firebase project.

### 1. Clone

```bash
git clone https://github.com/your-username/vu-compass.git
cd vu-compass
```

### 2. Firebase setup

1. Create a project at [console.firebase.google.com](https://console.firebase.google.com)
2. Add Android app with package name `com.vu.compass`
3. Download `google-services.json` into `android/app/`
4. Enable: Authentication (Email/Password), Cloud Firestore, Realtime Database, Cloud Messaging
5. Deploy Cloud Functions from `firebase/functions/`
6. Apply security rules from `firebase/firestore.rules` and `firebase/database.rules.json`

### 3. Signing key (for release builds)

```bash
keytool -genkey -v -keystore android/app/vu-compass-release.jks \
  -keyalg RSA -keysize 2048 -validity 10000 -alias vu-compass
```

Create `android/key.properties`:

```properties
storePassword=YOUR_PASSWORD
keyPassword=YOUR_PASSWORD
keyAlias=vu-compass
storeFile=vu-compass-release.jks
```

`key.properties`, `google-services.json`, and `.jks` files are all in `.gitignore`.

### 4. Run

```bash
flutter pub get
flutter run                     # debug
flutter build apk --release     # release APK
```

---

## How to use

- **Admin:** log in with an admin email → dashboard with route builder, user management, live map, notification sender
- **Driver:** log in → start trip → GPS tracking begins automatically
- **Student:** log in → dashboard shows next bus, schedule, live map, routine, volunteer option
- **Teacher:** log in → see your class routine
- **Volunteering:** student dashboard → Bus Volunteer → pick bus type & stop → start sharing

---

## Contributing

This is a university project. Not accepting outside contributions right now, but if you're from Varendra University and interested, get in touch.

---

## License

Proprietary — developed for Varendra University. All rights reserved.

[Privacy Policy](PRIVACY_POLICY.md)

---

## Credits

Built by the VU Compass team, Department of CSE, Varendra University.
