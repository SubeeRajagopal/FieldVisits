# FieldRoam (Field Visits Android App)

FieldRoam is a modern, offline-first Android application built with **Jetpack Compose** and **Room**, designed specifically for field agents, sales representatives, and auditors to log store visits, record outcomes, attach photos, and sync data reliably even under intermittent network connectivity.

---

## 🌟 Key Features

- **Offline-First Persistence**: Every visit form submission is instantly persisted to a local **Room database** before synchronization is attempted. App restarts, crashes, or sudden connectivity drops will never discard user work.
- **Rich Visit Logging**: Capture store names, visit outcomes (e.g., successful sale, stock check, closed), item counts, detailed notes, and optional store photos.
- **Camera Integration**: Seamlessly capture store photos using Android's camera launcher contracts, securely storing image files in app-private local storage.
- **Robust Sync Engine (`SyncEngine`)**:
  - Automatically tracks sync status (`PENDING`, `FAILED`, `SYNCED`), retry attempts, and detailed error messages.
  - Background synchronization powered by **WorkManager** (`VisitSyncWorker`), which listens for network connectivity to automatically retry failed submissions.
  - Manual retry action available on the dashboard.
- **Failure Simulation & Testing**: Includes a built-in toggle (`StubVisitEndpoint`) to simulate server outages or network failures, allowing developers and testers to inspect error handling, retry states, and successful recovery when the connection is restored.

---

## 🏛️ Architecture & Tech Stack

- **UI Framework**: Jetpack Compose & Material 3 (with custom light theme primary branding `#155E59`).
- **State Management**: Kotlin Coroutines and Flows (`StateFlow`, `collectAsStateWithLifecycle`).
- **Local Database**: Room persistence library (`VisitDatabase`, `VisitDao`, `VisitRepository`).
- **Background Work**: Android WorkManager for deferred network-aware synchronization.
- **Testing**: JUnit unit tests (`SyncEngineTest`) validating failed submission persistence, successful retry states, and idempotency for already-synced visits.

---

## 📂 Project Structure

```text
app/src/main/java/com/fieldvisit/
├── MainActivity.kt                 # Single-activity Compose UI (Dashboard & Visit Form)
└── data/
    ├── Visit.kt                    # Room Entity representing a field visit record
    ├── VisitDao.kt                 # Data Access Object for Room database queries
    ├── VisitDatabase.kt            # Room database instance provider
    ├── VisitRepository.kt          # Single source of truth coordinating local DB & sync
    ├── SyncEngine.kt               # Sync coordination logic & StubVisitEndpoint
    └── VisitSyncWorker.kt          # WorkManager worker for background sync retries
```

---

## 🚀 Getting Started

### Prerequisites
- Android Studio (Narwhal / Hedgehog or newer recommended)
- Android SDK (API 26+)

### Building and Running
Open the project root folder (`FieldRoam`) in **Android Studio**, let Gradle sync complete, and run the `app` configuration on an emulator or physical device.

To run unit tests via command line (requires Gradle):
```bash
./gradlew testDebugUnitTest
```

---

## 📦 Git Repository Initialization & Push

Because command-line Git tools require local Xcode Developer Tools configuration in this specific environment sandbox, you can initialize and push your repository by running the following commands in your terminal at the project root (`/Users/sarath/Documents/Codex/2026-12-18/FieldRoam`):

```bash
# 1. Initialize git repository
git init

# 2. Add all project files
git add .

# 3. Create initial commit
git commit -m "Initial commit: FieldRoam offline-first Android field visits app"

# 4. Add your remote repository URL (replace with your GitHub/GitLab URL)
git remote add origin https://github.com/your-username/FieldRoam.git

# 5. Push to remote
git branch -M main
git push -u origin main
```
