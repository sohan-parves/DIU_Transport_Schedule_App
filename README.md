# DIU Transport Schedule

An Android application for viewing and managing Daffodil International
University (DIU) transport schedules.

**Repository:**
[sohan-parves/DIU_Transport_Schedule_App](https://github.com/sohan-parves/DIU_Transport_Schedule_App)

------------------------------------------------------------------------

## Overview

DIU Transport Schedule is an Android app built with Kotlin and Jetpack
Compose. It provides a schedule-focused interface with route filtering,
search, a live map, notices, and configurable reminders.

The app uses Firebase services for remote schedule/notice data and
messaging, while keeping schedule data locally available through a
Room-backed repository.

## Features

-   **Transport schedules** --- View route information, start times, and
    departure times.
-   **Route filtering** --- Filter schedules by route, including
    separate handling for Friday routes.
-   **Search** --- Search schedule entries by route number, route name,
    route details, and times.
-   **Live map** --- Open the map screen and use location-based
    functionality.
-   **Notices** --- Read transport-related notices in a dedicated
    screen.
-   **Schedule reminders** --- Configure reminder notifications for
    upcoming schedule times.
-   **Notification preferences** --- Choose the reminder lead time and
    sound/vibration behavior.
-   **Local schedule cache** --- Previously loaded schedule data can
    remain available when the device is offline.
-   **Remote updates** --- Check for schedule and notice updates, with
    Firebase Cloud Messaging support for pushed updates.
-   **Appearance options** --- Switch between dark and light themes and
    use compact schedule display.
-   **In-app update flow** --- The Play Store build checks for available
    app updates.

## Screens

The app's main navigation contains four sections:

1.  **Home** --- Schedule list, route selection, and search.
2.  **Map** --- Live map screen.
3.  **Notice** --- Notice feed.
4.  **Profile** --- Route preferences and app settings.

## Tech Stack

  Technology                    Usage
  ----------------------------- ----------------------------------------
  Kotlin                        Primary application language
  Jetpack Compose               UI toolkit
  Material 3                    UI components and theming
  AndroidX Navigation Compose   Compose navigation dependency
  Room                          Local database and schedule cache
  Firebase Cloud Firestore      Remote schedule and notice data
  Firebase Cloud Messaging      Push notifications and update messages
  DataStore Preferences         Preference storage dependency
  Kotlin Coroutines & Flow      Asynchronous work and reactive state
  Google Play In-App Updates    Play Store update flow
  OSMDroid                      Map library
  Gradle Kotlin DSL             Build configuration

## Requirements

The current project configuration specifies:

-   **Android Studio** with Android Gradle Plugin support for the
    project.
-   **JDK 11** compatibility for Java source and Kotlin bytecode.
-   **Minimum Android SDK:** 30 (Android 11).
-   **Compile / Target SDK:** 36.
-   A Firebase project configured for the Android application.

The application ID is:

``` text
com.sohan.diutransportschedule
```

## Getting Started

### 1. Clone the repository

``` bash
git clone https://github.com/sohan-parves/DIU_Transport_Schedule_App.git
cd DIU_Transport_Schedule_App
```

### 2. Open the project

Open the cloned folder in Android Studio and allow Gradle to sync.

### 3. Configure Firebase

This project applies the Google Services Gradle plugin and uses Cloud
Firestore and Firebase Cloud Messaging.

To run it with your own Firebase project:

1.  Create or select a Firebase project.
2.  Register an Android app using the application ID
    `com.sohan.diutransportschedule`.
3.  Download that Firebase project's `google-services.json`.
4.  Place the file inside the app module:

``` text
app/google-services.json
```

5.  Configure the required Firestore data and Firebase Cloud Messaging
    setup for your environment.

**Important:** Do not commit private service-account credentials,
signing keys, passwords, or other secrets to the repository. Use your
own Firebase configuration and review access rules before deploying.

### 4. Build and run

Use Android Studio's **Run** action, or build from the project root:

``` bash
./gradlew assembleDebug
```

On Windows:

``` bat
gradlew.bat assembleDebug
```

## Project Configuration

The current Android module configuration includes:

  Setting          Value
  ---------------- ----------------------------------
  Application ID   `com.sohan.diutransportschedule`
  Minimum SDK      30
  Compile SDK      36
  Target SDK       36
  Version name     `1.5.5.22`
  Version code     `62`

These values describe the repository configuration and may change in
later commits.

## Permissions

Depending on the features you use, Android may request permissions for:

-   Internet and network access
-   Location access for map functionality
-   Notifications
-   Vibration
-   Exact alarms and scheduled reminders

Grant only the permissions needed for the features you want to use.
Android may show additional system settings for exact alarms or
background behavior.

## Project Structure

``` text
DIU_Transport_Schedule_App/
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── com/sohan/diutransportschedule/
│           ├── res/
│           └── AndroidManifest.xml
├── functions/
├── gradle/
├── build.gradle.kts
├── settings.gradle.kts
└── gradlew
```

The application source is organized into UI, navigation, data, database,
map, notice, notification, and app-feature areas.

## Current Status

This repository contains the Android application source code. Features,
dependencies, and configuration may evolve as the project is maintained.

## Author

**Sohan Parves**

-   GitHub: [@sohan-parves](https://github.com/sohan-parves)
-   Repository:
    [DIU_Transport_Schedule_App](https://github.com/sohan-parves/DIU_Transport_Schedule_App)

------------------------------------------------------------------------

If you find an issue, please use the repository's
[Issues](https://github.com/sohan-parves/DIU_Transport_Schedule_App/issues)
section.
