# Asquare Campus Mobile

Flutter app for **Asquare Campus** — one codebase for admins, mentors and students.

The app talks to the Asquare Campus Express API. By default it points to
`https://lms.asquaretechnologiesweb.com/api` (production). For local development
override the compile-time URL with `--dart-define=ASQUARE_CAMPUS_API_URL=...`.

## Getting started

```bash
flutter pub get
flutter test
flutter analyze

# Web against local backend
flutter run -d chrome --web-port=19010 \
  --dart-define=ASQUARE_CAMPUS_API_URL=http://localhost:5000/api

# Android emulator / iOS simulator
flutter run --dart-define=ASQUARE_CAMPUS_API_URL=http://10.0.2.2:5000/api
```

The server URL can also be changed at runtime from **Profile -> Server URL**.
Tokens are stored with `shared_preferences` under `asquare_campus.*` keys.

## Production build

```bash
flutter build apk --release \
  --dart-define=ASQUARE_CAMPUS_API_URL=https://lms.asquaretechnologiesweb.com/api
```

For iOS TestFlight builds via Codemagic, see [`IOS_CODEMAGIC.md`](IOS_CODEMAGIC.md).

## Repository

This is a separate repo from the web/backend repo (`asquare-campus`). The web
dashboard and Express API live there.
