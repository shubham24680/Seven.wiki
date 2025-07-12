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

## Fonts
## Colors
## Icons
