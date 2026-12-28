# WebChamp — Business Messaging Application

A Flutter business messaging client with account, contact, conversation and campaign-management interfaces backed by a configurable API.

## Features

- Account login, switching, saved accounts and token-refresh workflows
- Contact lists, groups, labels and CSV-import interface
- Conversation UI with voice, media and call-related components
- Campaign creation, messaging templates and bot-flow screens
- Team, subscription, message-log and settings screens

## Technology stack

Flutter · Dart · Provider · Riverpod · Dio · GoRouter · flutter_secure_storage · Agora RTC · media packages

## Getting started

### Prerequisites

- Flutter SDK and Dart compatible with [the project manifest](pubspec.yaml) (Dart constraint: `^3.11.5`).
- A supported device/emulator and the required platform development tools.
- Use an authorized backend, review client configuration locally and supply only approved environment values. Do not put service tokens, customer data, internal URLs or credentials in documentation.

### Run locally

```bash
git clone https://github.com/ShaheerAli5/webchamp_app.git
cd webchamp_app
flutter pub get
flutter run
```

### Development checks

```bash
flutter analyze
flutter test
```

## Code overview

- [`lib/features/auth/`](lib/features/auth/)
- [`lib/features/contacts/`](lib/features/contacts/)
- [`lib/core/network/`](lib/core/network/)
- [`lib/routes/app_routes.dart`](lib/routes/app_routes.dart)
- [`lib/ui/screens/`](lib/ui/screens/)

## Project status

The repository contains mobile client workflows and integrations. Availability of messaging, campaign and call functionality depends on the authorized backend and service configuration; no live delivery or platform approval is asserted.

Setup commands are provided as a development guide; a build or live deployment has not been verified as part of this documentation update.
