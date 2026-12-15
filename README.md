# Library App (Flutter)

A school library app built with **Flutter and Dart**, developed during the Systems
Development technical course. It follows Flutter's cross-platform structure, so the same
codebase targets Android, iOS, web and desktop.

## About this repository

This is the **Flutter project scaffold**, with the platform folders (Android, iOS, web,
Linux, macOS, Windows) and the default `lib/` structure. The application screens — book
registration and catalog lookup — were part of the course project but are not implemented
here yet.

The README you normally find in a Flutter project describes `flutter create`; this one
replaces it, because the interesting part of the repository is the structure, not the
generated boilerplate.

## What a Flutter project looks like

```
app_biblioteca_senai/
├── lib/               Dart source — where the app lives
├── test/              widget and unit tests
├── android/           Android platform project
├── ios/               iOS platform project
├── web/               web target
├── linux/  macos/  windows/    desktop targets
├── assets/            images, fonts and other resources
└── pubspec.yaml       dependencies and asset declarations
```

The platform folders are generated and mostly untouched: Flutter builds the same Dart
code for each one. That is the promise of the framework — one codebase, many targets.

## How to run

Needs the **Flutter SDK**.

```bash
git clone https://github.com/MariahBork/app_biblioteca_senai.git
cd app_biblioteca_senai
flutter pub get
flutter run
```

With a device or emulator connected, `flutter run` builds and installs. To pick a target:

```bash
flutter devices          # list available devices
flutter run -d chrome    # run in the browser
```

## Why Dart

Dart compiles both ahead-of-time (for release builds, giving native performance) and
just-in-time (for hot reload during development). Hot reload is the practical reason
Flutter is pleasant to work with: the UI updates in under a second without losing state,
which changes how quickly you can iterate on a layout.

## What I would do differently

- **Implement the screens.** The structure is the scaffold; the value would be the actual
  library flows — book list, search and loan.
- **Add tests in `test/`**, which today holds only the generated example.
- **Organise `lib/` by feature** (`features/books/`, `features/loans/`) instead of the
  default flat layout, which stops scaling once the app grows past a few screens.
- **Declare the assets in `pubspec.yaml`** as the images are added, since Flutter requires
  each asset path explicitly.

---

**Author:** Mariah Bork · Computer Science, Univali

*Project from the Systems Development technical course (SENAI).*
