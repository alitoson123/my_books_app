# My Books

A Flutter book browsing app using the Google Books API and the MVVM pattern.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white) ![Bloc](https://img.shields.io/badge/State-Bloc%2FCubit-5A45FF)

## Features

- Featured and newest books on the home screen
- A details page with rating, similar books and a preview link
- Animated splash screen
- Clear error messages when a request fails

## Architecture

Each feature is split into `Data` (models and repositories) and `Presentation` (views and view models). View models are Cubits, and repositories return `Either<Failure, T>`.

```text
lib/
├── Core/        API service, errors, service locator, shared widgets
└── Features/    home, Search, Splash
```

## Tech stack

Flutter · Bloc/Cubit · Dio · get_it · go_router · dartz · cached_network_image · url_launcher

## Getting started

You need the Flutter SDK (Dart 3.6.2 or newer) and an Android or iOS device or emulator.

```bash
git clone https://github.com/alitoson123/my_books_app.git
cd my_books_app
flutter pub get
flutter run
```

## Status

A learning project. The search screen is a layout only and is not connected to the API.

Related: [clean_arch_books_app](https://github.com/alitoson123/clean_arch_books_app) rebuilds this idea with Clean Architecture and offline caching.

## Author

**Ali Toson**, Flutter developer · [Portfolio](https://ali-toson.vercel.app) · [LinkedIn](https://www.linkedin.com/in/ali-toson/) · [GitHub](https://github.com/alitoson123)
