## Vision & Goals
Build a simple streaming app prototype like Netflix/Apple TV+.

### Who is your target audience?
- People who want a good story
- Age limit - 12+

### Platforms
- Mobile
- Tablet
- Desktop

## Core features
- **Onboarding:** Walkthrough screens to explain the app’s purpose.
- **Home Screen:** Content feed with sections (Trending, Popular, Recommended).
- **Search:** Search bar to find content by title, genre, etc.
- **Details Screen:** Show movie/series info, trailer, synopsis, cast, etc.
- **Profile Screen:** Static profile info (for now, placeholder details).

## Functional Requirements
- No user authentication
- Video Player with adaptive streaming of trailers of the movies
- Search & Filters
- Push Notifications

## Technical Requirements
- Flutter v3.32.2.
- REST API (HTTPS) 
- Clean Architecture (Design pattern)
- Go Router (Navigation)
- Shared Preference (Local Storage)
- Provider (State Management)
- Native Splash Screen and App Icons.

### Packages & Tools
- JSON serialize
- Build Runner
- video_player
- shimmer

## Architecture Overview
```bash
lib/
├── core/
│   ├── constants/
│   ├── utils/
│   ├── network/                # Base API client
│   ├── storage/                # SharedPreferences helper
│   ├── error/                  # Error handling classes
│   └── routes/                 # GoRouter setup
│
├── features/
│   ├── onboarding/
│   │   ├── presentation/       # OnboardingScreen, ViewModel
│   │   ├── domain/             # UseCases, Entities, Repos (abstract)
│   │   └── data/               # RepoImpl, DataSources
│
│   ├── movies/
│   │   ├── presentation/       # HomeScreen, SearchScreen, DetailScreen, ViewModels
│   │   ├── domain/             # MovieEntity, UseCases, Repos (abstract)
│   │   └── data/               # MovieRepoImpl, RemoteDataSource, DTOs
│
│   ├── profile/
│   │   ├── presentation/       # ProfileScreen
│   │   ├── domain/             # Entities, UseCases, Repos (abstract)
│   │   └── data/               # Implementations
│
├── main.dart
```

## Research
- Netflix
- Apple TV+

## Fonts
## Colors
## Icons

