# TrustMatch — Flutter Dating App

Professional dating app built with Flutter + Firebase.

## Stack
- Flutter 3.x / Dart 3.x
- Firebase Auth (Email, Google, Phone OTP)
- Cloud Firestore (real-time database)
- Firebase Storage (photo uploads)
- Riverpod (state management)
- go_router (navigation)
- Google Fonts (Cormorant Garamond + DM Sans)

## Setup (do this in order)

### 1. Flutter dependencies
```bash
flutter pub get
```

### 2. Firebase setup
Install FlutterFire CLI (once):
```bash
dart pub global activate flutterfire_cli
```

Generate firebase_options.dart for your project:
```bash
flutterfire configure --project=trustmatch-3507d
```

### 3. google-services.json
Download from Firebase Console → Project Settings → Android App
Place at: `android/app/google-services.json`

### 4. Firebase Console setup
- Authentication → Sign-in method → Enable: Email/Password, Google, Phone
- Firestore → Create database → asia-south1 → Test mode
- Storage → Get started → asia-south1 → Test mode

### 5. Firestore Rules
Copy `firestore.rules` content into Firebase Console → Firestore → Rules

### 6. Run
```bash
flutter run
```

## App Flow
Splash → Onboarding → Signup/Login → 10-step Profile Setup → Home

## Project Structure
```
lib/
  core/
    models/         # UserModel
    services/       # AuthService, UserService
    providers/      # Riverpod providers
    router/         # go_router config
    theme/          # AppTheme, AppColors
    data/           # Dummy data (dev only)
  features/
    auth/           # Login, Signup, Phone OTP
    onboarding/     # Splash, Intro, 10-step profile setup
    home/           # Daily matches
    profile/        # Profile detail view
    chat/           # Chat list + real-time chat
    settings/       # My profile + settings
```
