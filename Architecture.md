# Architecture & Tech Stack

Underseerr is built using modern **Kotlin Multiplatform (KMP)** and **Compose Multiplatform** (targeting Android, with iOS in progress).

## Tech Stack

* **Language**: [Kotlin 2.3](https://kotlinlang.org/)
* **UI Framework**: [Compose Multiplatform](https://www.jetbrains.com/lp/compose-multiplatform/)
* **Dependency Injection**: [Koin](https://insert-koin.io/)
* **Networking**: [Ktor](https://ktor.io/)
* **Database**: [Room (KMP)](https://developer.android.com/kotlin/multiplatform/room)
* **Image Loading**: [Coil 3](https://coil-kt.github.io/coil/)
* **Persistence**: [DataStore](https://developer.android.com/topic/libraries/architecture/datastore)
* **Logging**: [AppLogger](../composeApp/src/commonMain/kotlin/app/lusk/underseerr/util/AppLogger.kt)

## Design Pattern

The app follows **Clean Architecture** combined with **MVVM** (Model-View-ViewModel):

1. **UI Content**: Composable functions located in `composeApp`.
2. **Presentation**: ViewModels manage UI state and handle events.
3. **Domain**: Interfaces and models defining business logic.
4. **Data**: Repositories implementing data fetching (Ktor) and caching (Room).

## Module Structure

* `:androidApp`: Thin Android entry point.
* `:iosApp`: Thin iOS entry point (Xcode project).
* `:composeApp`: The core shared logic and UI.
  * `commonMain`: Shared code (95% of the app).
  * `androidMain`: Android-specific implementations (e.g., Biometrics).
  * `iosMain`: iOS-specific implementations.
* `:notification-relay`: Cloudflare Worker for community notifications.
* `:pro-backend`: Cloudflare Worker for premium subscriptions.
