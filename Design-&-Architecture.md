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

## Navigation Flow

## Fonts
- [Nunito](https://fonts.google.com/specimen/Nunito?preview.text=Movies&query=Nunito)

## Colors
- ["#f8f9fa","#e9ecef","#dee2e6","#ced4da","#adb5bd","#6c757d","#495057","#343a40","#212529"] 
<img width="160" height="120" alt="Image" src="https://github.com/user-attachments/assets/acec23d0-c1a4-44cc-a599-8ad7ee3cf55c" />

## Icons
- **Filled:** [Iconsax Bold Oval Icons](https://www.svgrepo.com/collection/iconsax-bold-oval-icons/)
- **Bordered:** [Solar Linear Icons](https://www.svgrepo.com/collection/solar-linear-icons/)

