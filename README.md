# gr1p_ai: UI Mockup (touch_my_grip_)

A clickable Flutter mockup of **gr1p_ai**, an app concept that scans your hand with the phone camera and recommends a firearm that fits your grip ("Precision with a hand scan, perfect firearm match").

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Android-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)

> UI mockup only. There is no hand analysis, recommendation logic, backend or real login. The home screen uses placeholder content, and the camera screen shows a live preview but does not process images.
>

## Screens

- **Landing**: "Get Started" screen with Login and Skip options.
- **Login / Register**: form layouts with reusable text fields and buttons.
- **Main shell**: bottom navigation (Home, Scan, Settings) built with `google_nav_bar`.
- **Home**: greeting, a horizontal "Types of Guns" row and a "Guns for you" list (placeholder items).
- **Scan**: profile header, a short explanation and a **Scan Now** button that opens the camera.
- **Camera**: full-screen live preview (`camera` package) with torch toggle, front/rear camera switch and close.
- **Settings**: profile header and rows for Edit Profile, Password Change, Favorites, Language, Notifications and Theme; Edit Profile and Password Change open their own form screens.

## What the code demonstrates

- Feature-first folder layout (`features/auth`, `features/dashboard`, `features/landing`).
- Centralised named routes (`globals/routes.dart`) and a shared `ThemeData` (`globals/theme.dart`).
- Working with the `camera` plugin: listing cameras, initialising a `CameraController`, switching lenses and controlling the torch.
- Small reusable widgets (`BigButton`, `SmallButton`, `MyTextfield`, `ScrollRow`).

## Tech stack

Flutter, Dart, camera, google_nav_bar, google_fonts, glossy, gap, intl, external_path.

## Project structure

```
lib/
├── main.dart                     # MaterialApp with named routes, starts on the landing screen
├── globals/
│   ├── routes.dart               # all route names and builders
│   └── theme.dart                # light theme
├── features/
│   ├── landing/                  # landing screen
│   ├── auth/                     # login, register
│   └── dashboard/
│       ├── main_screen.dart      # bottom navigation shell
│       ├── home/                 # home screen
│       ├── scan/                 # scan intro + camera preview
│       ├── setting_screen.dart   # settings list
│       └── settings/             # profile and password forms
└── widgets/                      # buttons, text field, horizontal scroll row
```

## Getting started

```bash
git clone https://github.com/Moinvyrn/touch_my_grip_.git
cd touch_my_grip_
flutter pub get
flutter run
```

Run it on a physical Android device to try the camera screen. iOS is not set up yet: `ios/Runner/Info.plist` has no `NSCameraUsageDescription`, which the camera plugin requires.

## About

Built by Mueen Aly, a mobile developer working with Flutter, Swift and Kotlin.
Portfolio: https://portfolio.mwien.com · GitHub: https://github.com/Moinvyrn

## License

[MIT](LICENSE)
