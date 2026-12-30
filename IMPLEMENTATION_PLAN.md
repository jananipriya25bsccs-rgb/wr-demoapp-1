# TinyAuthors Implementation Plan

## Goal

TinyAuthors is an offline-first children's storytelling app for young authors and their families.
The finished app lets a child browse stories, create and edit a story, add simple illustrations,
listen to stories, manage a personal library, and adjust an age-friendly theme and reading settings.

## Screens

| Area | Screen | Purpose |
|---|---|---|
| Onboarding | Welcome | Introduce TinyAuthors and enter a child profile |
| Home | Discover | Featured stories, continue reading, and quick create action |
| Library | My Stories | Filter, search, open, edit, or delete locally saved stories |
| Create | Story Builder | Add title, genre, cover, pages, and narration-friendly text |
| Read | Reader | Immersive page-by-page story reading |
| Profile | Settings | Child profile, reading preferences, theme, and accessibility |

Bottom navigation: `Home`, `Create`, `My Stories`, `Profile`.

## Data model and persistence

- `Story`: id, title, author, genre, coverIndex, pages, ageRange, isFavorite, progress, createdAt, updatedAt.
- `StoryPage`: pageNumber, text, illustrationIndex.
- `ChildProfile`: displayName, age, themePreference, readingSize.
- Persistence: SharedPreferences/JSON for an offline-first prototype, with repository interfaces ready for Hive or a backend later.
- Assets: bundled Flutter illustrations and icons, no network dependency.

## Theme and structure

- Material 3 with light and dark themes, rounded components, high contrast text, and large touch targets.
- `lib/app.dart`: app composition, theme mode, navigation.
- `lib/main.dart`: initialization and app entry point.
- `lib/core/theme/`: Material 3 light/dark themes and typography.
- `lib/core/constants/`: colors, spacing, genre and illustration values.
- `lib/data/models/`: story, story page, and profile models.
- `lib/data/repositories/`: JSON-backed local persistence and repository contracts.
- `lib/features/home/`: discovery and continue-reading UI.
- `lib/features/library/`: library, search, filtering, and story actions.
- `lib/features/editor/`: story metadata and page editor.
- `lib/features/reader/`: reader controls and page display.
- `lib/features/profile/`: profile and reading settings.
- `lib/widgets/`: reusable cards, navigation, and empty states.

## Milestones

| Milestone | Deliverable | Verification and screenshot |
|---|---|---|
| M1 | Flutter Android/web scaffold, app theme, model and local repository foundations | `flutter analyze`, `flutter test`, `01-foundation.png` |
| M2 | Welcome flow and Material 3 bottom navigation shell | `flutter analyze`, `flutter test`, `02-navigation.png` |
| M3 | Home discovery and continue-reading dashboard | `flutter analyze`, `flutter test`, `03-home.png` |
| M4 | My Stories library with search, favorites, and local persistence | `flutter analyze`, `flutter test`, `04-library.png` |
| M5 | Story editor and reader with page creation and progress | `flutter analyze`, `flutter test`, `05-create-reader.png` |
| M6 | Profile/settings, dark theme, polish, accessibility, and release verification | `flutter analyze`, `flutter test`, `06-profile.png` |

## Verification

At every milestone:

1. Run `flutter pub get`.
2. Run `flutter analyze` and require zero errors.
3. Run `flutter test` and require passing tests.
4. Run `flutter run -d chrome --web-port=8080`.
5. Capture one real development screenshot.

## Risks and open questions

- Android SDK availability may limit device/emulator verification even though Android/web targets are created.
- SharedPreferences is suitable for the prototype but may need migration for large media-rich story libraries.
- Speech synthesis and advanced text-to-speech are not guaranteed on every web browser or Android device.
- The remote repository is connected; screenshot capture and release artifacts require local Flutter/Chrome tooling.
