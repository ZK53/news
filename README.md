# Khabar — Flutter News App

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart&logoColor=white)
![Material 3](https://img.shields.io/badge/Material-3-757575?logo=materialdesign&logoColor=white)

Khabar is a cross-platform news reading application built with Flutter. It offers a small,
self-contained news experience: a featured-story carousel, category-based exploration, title
search, a bookmark list with swipe-to-delete, a weather dashboard, and an article reader.

The current version is a **presentation-focused prototype**. All articles, authors, dates,
bookmarks, and weather values are hardcoded in the application. There is no backend, database,
authentication, or network layer.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Screens and Flow](#screens-and-flow)
- [Technologies and Packages](#technologies-and-packages)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [How to Run](#how-to-run)
- [Project Structure](#project-structure)
- [Known Limitations](#known-limitations)
- [Author](#author)

---

## Overview

Khabar opens with a branded splash screen, introduces the app through a welcome screen, and then
passes through a location-style onboarding step before reaching the main experience. The main app
is organized around four bottom-navigation destinations: **Home**, **Explore**, **Bookmark**, and
**Weather**.

The interface uses Flutter's Material 3 widgets, the bundled **Schibsted Grotesk** font family,
SVG artwork rendered with `flutter_svg`, and a shared color palette defined in
`lib/core/theme/app_colors.dart`.

> **Note:** Headlines, authors, dates, images, and weather values are local placeholders. Nothing
> in the app is fetched from a live service.

---

## Features

### Onboarding

- Splash screen displaying the Khabar logo for two seconds before navigating onward.
- Welcome screen with a gradient background, city illustration, product description, and an
  **Explore** call-to-action.
- Location-style onboarding step with a static map illustration and a **Get Started** button that
  enters the main app.

### Home

- Static greeting header with the user's name, date, and a weather summary.
- Featured-article carousel (`PageView`) with image, title, and author overlay.
- Horizontally scrolling **Most Popular** section with thumbnail, title, and category.
- Tapping a story opens the article detail screen.
- Custom bottom navigation with an animated selected-state pill.

### Explore and Search

- Category filter chips: `Travel`, `Technology`, and `Business`.
- Featured layout for the first story in the selected category, followed by a compact list of the
  remaining stories.
- Full-screen search with autofocus, submit-on-keyboard-action, and a clear button.
- Search results filtered by article title (case-insensitive), with per-category result counts,
  category tabs, and empty states.
- Empty state when a selected category has no matching sample articles.

### Bookmarks

- Pre-populated list of seven sample bookmarks.
- Swipe left on a bookmark to trigger a delete confirmation dialog.
- Confirming removes the item; cancelling keeps it.
- **No Bookmarks Yet** empty state after all items are removed.

### Article Reader

- Full-width hero image, title, author, and date.
- Bookmark icon that toggles between outlined and filled states.
- Back navigation and a share button.
- Static article body shared by every story.

### Weather

- Current conditions panel for Cairo, Egypt, including temperature, condition, and "feels like"
  value.
- Four statistic cards: Fahrenheit, pressure, UV index, and humidity.
- **Change Location** button that opens the map onboarding screen.

### Design

- Material 3 enabled with a custom seed color and a centralized `AppColors` palette.
- Bundled **Schibsted Grotesk** family at weights 400–900, including italics.
- Reusable widgets for bottom navigation, the search field, and the primary button.
- SVG assets rendered through `flutter_svg`; raster artwork stored locally.
- Light theme only; no dark theme or theme switching is implemented.

---

## Screens and Flow

```text
SplashScreen (2-second delay)
      │
      ▼
WelcomeScreen ──"Explore"──▶ Mapscreen ──"Get Started"──▶ HomeScreen
                                                            │
             ┌──────────────┬──────────────┬───────────────┘
             ▼              ▼              ▼
       ExploreScreen   BookmarkScreen  WeatherScreen
             │                              │
             ▼                              ▼
       SearchScreen                  Mapscreen (Change Location)
             │                              │
             ▼                              └──"Get Started"──▶ HomeScreen
     SearchResultsScreen

HomeScreen ──tap story──▶ ArticleScreen (pushed; back returns to Home)
```

| Screen | File | Responsibility |
| --- | --- | --- |
| Splash | `lib/features/onboarding/view/splash_screen.dart` | Logo display and timed entry |
| Welcome | `lib/features/onboarding/view/welcome_screen.dart` | Introduction and call-to-action |
| Location | `lib/features/onboarding/view/mapscreen.dart` | Static map onboarding and entry to Home |
| Home | `lib/features/home/view/home_screen.dart` | Featured carousel and popular stories |
| Explore | `lib/features/explore/view/explore_screen.dart` | Category browsing and featured story |
| Search | `lib/features/explore/view/search_screen.dart` | Query input |
| Search Results | `lib/features/explore/view/search_results_screen.dart` | Filtered results and category counts |
| Article | `lib/features/article/views/article.dart` | Article detail, bookmark toggle, share button |
| Bookmark | `lib/features/book_mark/view/bookmark_screen.dart` | Saved list and swipe-to-delete |
| Weather | `lib/features/weather/view/weather_screen.dart` | Static weather dashboard |

---

## Technologies and Packages

| Category | Details |
| --- | --- |
| Framework | Flutter with Material 3 (`useMaterial3: true`) |
| Language | Dart (`sdk: ^3.13.3`) |
| State management | Built-in `StatefulWidget` / `setState`; no third-party state package |
| Navigation | Imperative Navigator 1.0 with `MaterialPageRoute` |
| SVG rendering | [`flutter_svg`](https://pub.dev/packages/flutter_svg) `^2.3.0` |
| Icons | `cupertino_icons` `^1.0.8` and Material Icons |
| Linting | `flutter_lints` `^6.0.0` |
| Backend | None |
| Local persistence | None |
| Authentication | None |

The project does not directly depend on an HTTP client, database, Firebase, Supabase, preference
storage, routing package, dependency-injection package, or code-generation setup. Platform folders
for Android, iOS, Web, Windows, macOS, and Linux are present in the repository.

---

## Architecture

The codebase follows a lightweight **feature-first** organization:

- `lib/core/` contains cross-cutting code: asset path constants, the color palette, and reusable
  widgets.
- `lib/features/` groups screens by domain: `onboarding`, `home`, `explore`, `article`,
  `book_mark`, and `weather`. Each feature currently exposes only a `view/` or `views/` layer.

The application is presentation-layer only:

- Screens are implemented as `StatelessWidget` or `StatefulWidget`.
- Local UI state (selected category, bookmark toggle, deletion confirmation, search text) is
  handled with `setState`, `TextEditingController`, and `ValueListenableBuilder`.
- Sample data is declared beside the screens that render it. `HomeScreen` and `BookmarkScreen`
  declare their own lists, while `ExploreScreen` declares the shared `Article` model and sample
  list consumed by the search screens.
- Navigation is performed directly from widget callbacks using `Navigator.push`,
  `Navigator.pushReplacement`, and `Navigator.pop`. There are no named routes or route observers.
- Bottom-navigation switching replaces the current route, so each destination is rebuilt when
  revisited.

There are no `data`, `domain`, repository, service, or dependency-injection layers, and no API
clients or data sources. Adding a real backend would require introducing those layers rather than
extending an existing abstraction.

---

## Getting Started

### Prerequisites

- Flutter SDK providing Dart SDK `^3.13.3` (Dart 3.13.3 or newer, below 4.0.0), as declared in
  `pubspec.yaml`.
- A configured target toolchain:
  - Android Studio / Android SDK for Android
  - Xcode for iOS and macOS
  - Visual Studio with the Desktop development with C++ workload for Windows
  - A web browser for web
  - Linux desktop build dependencies for Linux
- Git, to clone the repository.

### Clone the Repository

```bash
git clone https://github.com/ZK53/news.git
cd news
```

### Install Dependencies

```bash
flutter pub get
```

All images and fonts used by the app are committed under `assets/`, so no additional asset
downloads are required.

---

## Configuration

No configuration is required to run the app:

- There are no environment variables or `.env` files.
- There are no API keys, tokens, endpoints, or credentials.
- There is no Firebase or Supabase project to connect.
- There is no backend base URL to set.

Application-level configuration lives in code:

| Setting | Location |
| --- | --- |
| App title, theme, seed color, entry screen | `lib/main.dart` |
| Color palette | `lib/core/theme/app_colors.dart` |
| Asset and icon path constants | `lib/core/constants/image_assets.dart` |
| Registered image assets | `pubspec.yaml` (`assets/images/`) |
| Font family registration | `pubspec.yaml` (`Schibsted Grotesk`) |
| Lint rules | `analysis_options.yaml` |

The `assets/fonts/` directory is registered through the `fonts` section of `pubspec.yaml`, while
`assets/images/` is registered as an asset directory. Some path constants in `image_assets.dart`
reference files that are not present in the repository; see
[Known Limitations](#known-limitations).

---

## How to Run

List available devices:

```bash
flutter devices
```

Run on the default/active device:

```bash
flutter run
```

Run on a specific platform:

```bash
flutter run -d chrome      # Web
flutter run -d windows     # Windows desktop
flutter run -d <device-id> # Android or iOS device from `flutter devices`
```

Build a release artifact:

```bash
flutter build apk          # Android APK
flutter build web          # Web bundle
flutter build windows      # Windows executable
```

Run static analysis:

```bash
flutter analyze
```

> There is no `test/` directory and the repository contains no automated tests, so `flutter test`
> is not part of the current workflow.

---

## Project Structure

```text
news/
├── android/                     # Generated Android platform project
├── ios/                         # Generated iOS platform project
├── web/                         # Generated web platform project
├── windows/                     # Generated Windows platform project
├── macos/                       # Generated macOS platform project
├── linux/                       # Generated Linux platform project
├── assets/
│   ├── fonts/
│   │   └── Schibsted Grotesk/   # Bundled text family (400–900, regular + italic)
│   └── images/                  # Article art, avatars, map, weather, logo and nav SVGs
├── lib/
│   ├── main.dart                # Entry point, MaterialApp, theme setup
│   ├── core/
│   │   ├── constants/
│   │   │   └── image_assets.dart    # Centralized image/SVG path constants
│   │   ├── theme/
│   │   │   └── app_colors.dart      # Shared color palette
│   │   └── widgets/
│   │       ├── app_bottom_nav.dart      # Animated four-tab bottom navigation
│   │       ├── custom_search_field.dart # Rounded reusable search input
│   │       └── custon_bottom.dart       # Reusable primary button
│   └── features/
│       ├── article/
│       │   └── views/
│       │       └── article.dart          # Article detail screen
│       ├── book_mark/
│       │   └── view/
│       │       └── bookmark_screen.dart  # Bookmark list and delete confirmation
│       ├── explore/
│       │   └── view/
│       │       ├── explore_screen.dart        # Category feed + shared Article model
│       │       ├── search_screen.dart         # Search input
│       │       └── search_results_screen.dart # Filtered results
│       ├── home/
│       │   └── view/
│       │       └── home_screen.dart      # Featured carousel and popular list
│       ├── onboarding/
│       │   └── view/
│       │       ├── splash_screen.dart    # Timed splash
│       │       ├── welcome_screen.dart   # Introduction
│       │       └── mapscreen.dart        # Map/location onboarding
│       └── weather/
│           └── view/
│               └── weather_screen.dart   # Static weather dashboard
├── analysis_options.yaml        # flutter_lints configuration
├── pubspec.yaml                 # Dependencies, assets, fonts
└── pubspec.lock                 # Resolved dependency versions
```

---

## Known Limitations

The following points describe the current implementation so that prototype behavior is not
mistaken for production functionality:

- **No live data.** News, authors, dates, categories, and weather values are hardcoded in the
  screen files. There is no network or backend integration.
- **No persistence.** The bookmark toggle in `ArticleScreen` is local to that screen, and the list
  in `BookmarkScreen` is a separate hardcoded list. Deletions are lost when the screen is rebuilt
  by bottom-navigation switching.
- **Share is not implemented.** The share button in the article screen has an empty callback.
- **"See More" is a label.** The text beside **Most Popular** on the home screen is not tappable.
- **Explore and search results are display-only.** Their story tiles do not open the article
  detail screen; only home-screen stories do.
- **Sample categories are narrow.** All four Explore articles are categorized as `Travel`, so the
  `Technology` and `Business` filters show the "No articles" state.
- **One article body.** Every article opens with the same static body text, regardless of the
  selected story.
- **Location step is decorative.** The onboarding map is a static image, and its search field uses
  a fixed placeholder name and is not connected to any location service.
- **"Change Location" does not select a location.** It opens the map onboarding screen, whose
  **Get Started** button returns to Home rather than to the weather screen.
- **Light theme only.** Only a light `ThemeData` is defined; no `darkTheme` or theme switching is
  implemented.
- **Unresolved asset constants.** `image_assets.dart` references paths such as
  `assets/images/article_*.jpg`, `assets/images/avatar_*.jpg`, and `assets/icons/*.svg` that are
  not present in the repository. Existing screens use hardcoded paths for the images that are
  actually bundled.
- **No automated tests.** The repository has no test suite.

---

## Author

- **Repository owner:** [@ZK53](https://github.com/ZK53)
- **Git commit author:** `zeyvd1`

Repository: [github.com/ZK53/news](https://github.com/ZK53/news)
