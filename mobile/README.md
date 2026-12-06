# Lumo Gestão — Mobile

Flutter employee application for attendance, working hours, leave requests, private documents, notifications and profile management. Attendance workflows include selfie capture and GPS accuracy checks.

## Local setup

```bash
flutter pub get
flutter run --dart-define=SUPABASE_URL=https://YOUR-PROJECT.supabase.co --dart-define=SUPABASE_PUBLISHABLE_KEY=YOUR_PUBLIC_KEY --dart-define=PASSWORD_RESET_REDIRECT_URL=https://YOUR-DOMAIN/set-password
```

Use a test backend and public client credentials only. Never embed service-role or provider secrets.

## Verification

```bash
dart format --output=none --set-exit-if-changed .
flutter analyze
flutter test
```

## Structure

- `lib/core/`: configuration, networking and theme
- `lib/models/`: application models
- `lib/screens/`: screens and workflows
- `lib/services/`: integrations and data access
- `lib/widgets/`: reusable components

Verify session handling, location permissions and private document access before production use. See [architecture and verification](../docs/ARCHITECTURE.md).
