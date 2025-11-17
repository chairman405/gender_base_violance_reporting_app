Gender Violence Reporting App (Flutter + Firebase)
Overview

This Flutter app allows users to report gender-based violence anonymously or with registration.
Users can:

Submit reports with text, images, and audio

View a real-time list of reports

Access detailed reports

Call emergency contacts

Toggle light/dark theme

This project uses Firebase for backend: Authentication, Firestore, and Storage.

Features

Authentication: Email/password login, register, and anonymous sign-in

Report Submission: Includes name, contact, location, description, images, and audio

Report Listing: Real-time updates from Firestore

Report Details: Full view of report with media

Emergency Call: Quick call buttons for safety

Theme Support: Light and Dark modes

Clean Architecture: Services, Providers, Screens, Widgets, Utils

Project Structure
lib/
├─ main.dart
├─ firebase_options.dart
├─ app_theme.dart
├─ utils/
│  ├─ constants.dart
│  └─ validators.dart
├─ services/
│  ├─ firebase_service.dart
│  └─ media_service.dart
├─ providers/
│  ├─ auth_provider.dart
│  ├─ report_provider.dart
│  └─ settings_provider.dart
├─ screens/
│  ├─ splash_screen.dart
│  ├─ auth_screen.dart
│  ├─ home_screen.dart
│  ├─ report_form_screen.dart
│  ├─ report_list_screen.dart
│  └─ report_detail_screen.dart
└─ widgets/
   └─ report_card.dart
assets/
├─ images/
└─ audio/

Setup Instructions
1️⃣ Prerequisites

Flutter SDK ≥ 3.3.0

Firebase project setup

Android/iOS device or emulator

2️⃣ Firebase Setup

Install Firebase CLI:

dart pub global activate flutterfire_cli


Configure Firebase:

flutterfire configure


Add Firebase config files:

Android: android/app/google-services.json

iOS: ios/Runner/GoogleService-Info.plist

Enable Firebase services:

Authentication: Email/Password & Anonymous

Firestore Database

Firebase Storage

3️⃣ Install Dependencies
flutter pub get

4️⃣ Android Permissions

Add to android/app/src/main/AndroidManifest.xml:

<uses-permission android:name="android.permission.CAMERA"/>
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>

5️⃣ iOS Permissions

Add to ios/Runner/Info.plist:

<key>NSCameraUsageDescription</key>
<string>Need camera to capture images</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>Need access to photo library</string>
<key>NSMicrophoneUsageDescription</key>
<string>Need microphone to record audio</string>

6️⃣ Run the App
flutter run


Splash screen → Auth → Home

Submit a report with optional media

Check Firestore for new report and Storage for uploaded files

7️⃣ Optional Demo Report

Add this snippet in main.dart after Firebase initialization to create a demo report:

final reportProvider = ReportProvider();
await reportProvider.addReport(
  reporterName: 'Demo User',
  contact: 'demo@example.com',
  location: 'Test City',
  description: 'This is a test report for app testing.',
  mediaFiles: {},
);

8️⃣ Notes

Replace emergency numbers in constants.dart with local hotlines

Anonymous users can report without logging in

Ensure audio recording stops before submitting

Secure Firestore rules before production

Dependencies

firebase_core, firebase_auth, cloud_firestore, firebase_storage

provider

image_picker, flutter_sound, path_provider, audioplayers

intl, url_launcher
