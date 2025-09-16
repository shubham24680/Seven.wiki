## Architecture Overview
```bash
lib/
├── core/
│   ├── constants/                # App-wide constants (colors, strings, etc.) 
│   │   └── assets/
│   │       ├── images/           # PNG, SVGs
│   │       ├── icons/
│   │       └── fonts/
│   ├── error/                    # Custom error classes
│   ├── services/                 # Base API client, interceptors
│   ├── storage/                  # SharedPreferences helpers
│   ├── router/                   # GoRouter setup and config
│   ├── utils/                    # Helpers, extensions, formatters
│   └── widgets/                  # Common reusable widgets (buttons, loaders, etc.)
│ 
├── models/                       # UI-level models or DTOs (optional, if not in data layer)
│ 
├── features/                     # Feature-based folder organization
│   ├── splash/                   # Splash flow
│   │   ├── presentation/         # SplashScreen
│   │   └── provider/             # SplashProvider
│   │
│   ├── onboarding/               # Onboarding flow
│   │   ├── presentation/         # OnboardingScreen, Page widgets
│   │   └── provider/             # OnboardingViewModel or Provider
│   │
│   ├── movies/                   # Movies feature module
│   │   ├── presentation/
│   │   │   ├── screens/          # Home, Search, Detail screens
│   │   │   └── widgets/          # MovieCard, MovieSlider, etc.
│   │   ├── domain/               # OPTIONAL
│   │   │   ├── entities/         # MovieEntity, GenreEntity
│   │   │   ├── usecases/         # GetPopularMovies, SearchMovies
│   │   │   └── repositories/     # Abstract repos
│   │   └── provider/             # MovieProvider, SearchProvider
│   │
│   └── profile/
│       ├── presentation/         # ProfileScreen
│       └── provider/             # ProfileProvider

main.dart                         # Entry point

```

## Navigation Flow
<img width="1121" height="600" alt="Image" src="https://github.com/user-attachments/assets/4924c431-c344-4433-84d9-f6801f107b6f" />

## Fonts
- [Nunito](https://fonts.google.com/specimen/Nunito?preview.text=Movies&query=Nunito)

## Colors
- **Black:** [Black](https://coolors.co/palette/f8f9fa-e9ecef-dee2e6-ced4da-adb5bd-6c757d-495057-343a40-212529)
- **Violet:** [Violet](https://coolors.co/palette/10002b-240046-3c096c-5a189a-7b2cbf-9d4edd-c77dff-e0aaff)
- **Red:** [Red](https://coolors.co/palette/250902-38040e-640d14-800e13-ad2831)
- **Other:** [Optional](https://coolors.co/palette/f72585-b5179e-7209b7-560bad-480ca8-3a0ca3-3f37c9-4361ee-4895ef-4cc9f0)

## Icons
- **Filled:** [Iconsax Bold Oval Icons](https://www.svgrepo.com/collection/iconsax-bold-oval-icons/)
- **Bordered:** [Solar Linear Icons](https://www.svgrepo.com/collection/solar-linear-icons/)
### Alternative: 
- **Bordered:** [Scarlab Oval Line](https://www.svgrepo.com/collection/scarlab-oval-line-icons/)
- **Duo:** [Scarlab Duotone Line](https://www.svgrepo.com/collection/scarlab-duotone-line-vectors/)
- **Filled:** [Scarlab Solid Oval Interface](https://www.svgrepo.com/collection/scarlab-solid-oval-interface-icons/)

## Layout
- 360 x 690 (default)
- android & IOS (portrait up only)
