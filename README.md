# ClassHouse

**An offline-first Android learning platform for discovering courses and watching educational video content.**

ClassHouse organizes educational content into categories, courses, units, and individual lessons. Users can explore course materials, watch video lessons, and manage their favorite courses through a clean Android interface.

## Features

- **Course Discovery:** Browse courses organized by educational categories.
- **Structured Learning:** Navigate courses through units and individual lessons.
- **Video Playback:** Watch educational content using ExoPlayer.
- **Favorites:** Save and manage favorite courses.
- **Offline Data:** Store and retrieve course content locally using Room.
- **Modular UI Components:** Reusable interface components and dedicated screens for different features.

## Architecture

The application follows a repository-based architecture with a clear separation between UI, presentation logic, and data access.

- **UI:** Jetpack Compose and Material 3.
- **Presentation:** ViewModels and StateFlow for UI state management.
- **Navigation:** Navigation Compose.
- **Data Layer:** Repository pattern with Room as the local data source.
- **Dependency Injection:** Hilt.
- **Asynchronous Operations:** Kotlin Coroutines and Flow.

## Tech Stack

| Technology | Purpose |
|---|---|
| Kotlin | Primary language |
| Jetpack Compose | Declarative UI |
| Room | Local persistence |
| Hilt | Dependency injection |
| Navigation Compose | Screen navigation |
| Kotlin Coroutines & Flow | Asynchronous programming |
| Media3 ExoPlayer | Video playback |

## Screenshots

<p align="center">
  <img src="https://github.com/arzhangap/classHouse/assets/17007550/1e5e46aa-af42-4eef-aff3-079b48841b7b" width="180"/>
  <img src="https://github.com/arzhangap/classHouse/assets/17007550/795e086f-44dd-43f5-985c-11b16913f58f" width="180"/>
  <img src="https://github.com/arzhangap/classHouse/assets/17007550/537032ae-4a23-42e6-a7dd-6307186dc80c" width="180"/>
  <img src="https://github.com/arzhangap/classHouse/assets/17007550/1262cabd-b546-45a3-a067-2b843119d004" width="180"/>
  <img src="https://github.com/arzhangap/classHouse/assets/17007550/3918f4bf-bade-4ebb-b57c-fafecafacecd" width="180"/>
</p>

## Data Source

ClassHouse currently uses locally stored course data. Its repository-based data layer provides a foundation for extending the application with a remote API in the future.

## Requirements

- Android Studio
- JDK 17
- Android SDK 34
- Minimum Android version: Android 7.0 (API 24)

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/arzhangap/classHouse.git
   ```

2. Open the project in Android Studio.
3. Allow Gradle to synchronize dependencies.
4. Run the application on an Android device or emulator.
