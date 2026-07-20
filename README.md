# AmitTube 📺

A single-screen Android app that recreates the look and feel of a YouTube-style video page — a video player up top and a scrollable comments section below. Built as a UI/layout practice project using native Android Views.

## Screenshot

<p align="center">
  <img src="screenshots/home_screen.png" width="320" alt="AmitTube home screen showing the video player and comments list" />
</p>

> Note: this is a UI mockup image generated from the app's actual layout for preview purposes, since no build/emulator screenshot was available at the time this README was written. Feel free to replace it with a real device/emulator screenshot.

## Features

- 🎬 **Built-in video player** — plays a bundled local video using Android's `VideoView`, with the standard `MediaController` overlay (play/pause, seek bar, timestamps).
- 💬 **Comments section** — a YouTube-style comments list with a comment count, styled below the player.
- 📱 **Edge-to-edge UI** — uses `EdgeToEdge.enable()` and window insets handling for a modern, immersive layout.
- 🧱 **Simple, single-Activity architecture** — easy to read and extend (`MainActivity` + `ConstraintLayout`).

## Tech Stack

| Component        | Details                        |
|-------------------|---------------------------------|
| Language          | Java                            |
| Min SDK           | 24                               |
| Target / Compile SDK | 36                          |
| UI Toolkit        | Android Views + ConstraintLayout |
| Build System      | Gradle (Android Gradle Plugin 8.11.0) |
| Key libraries     | AndroidX AppCompat, Material Components, Activity, ConstraintLayout |

## Project Structure

```
amit-tube/
├── app/
│   ├── build.gradle
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml
│           ├── java/com/nullsec/amittube/
│           │   └── MainActivity.java     # Sets up the video player + insets
│           └── res/
│               ├── layout/activity_main.xml   # Video player + comments UI
│               ├── raw/                        # Bundled sample video
│               └── mipmap-*/                   # App launcher icons
├── build.gradle
├── settings.gradle
└── gradle/
```

## Getting Started

### Prerequisites

- [Android Studio](https://developer.android.com/studio) (Giraffe or newer recommended)
- JDK 11+
- An Android device or emulator running **API 24 (Android 7.0)** or higher

### Clone & Run

```bash
git clone https://github.com/dedsechack-1337/amit-tube.git
cd amit-tube
```

1. Open the project in Android Studio.
2. Let Gradle sync (it will download the dependencies listed in `gradle/libs.versions.toml`).
3. Run the app on an emulator or physical device via **Run ▶**.

### Build from the command line

```bash
./gradlew assembleDebug
```

The generated APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## How It Works

`MainActivity` loads `activity_main.xml`, which contains:

- A `VideoView` (`video_player`) that plays a video bundled in `res/raw/`.
- A `MediaController` attached to the `VideoView` for playback controls.
- A `TextView` header showing "Comments" and a like/comment count.
- A `LinearLayout` of static `TextView` comments underneath.

This makes the project a handy starting point for learning how `VideoView`, `MediaController`, `ConstraintLayout`, and edge-to-edge window insets work together in a real-looking Android UI.

## Roadmap Ideas

- [ ] Replace the static comment list with a `RecyclerView` fed by a data model
- [ ] Add support for playing videos from a URL / streaming source
- [ ] Add a like/subscribe button row
- [ ] Persist comments with a local database (Room)

## License

No license has been specified for this project yet. Consider adding one (e.g. MIT) so others know how they can use your code.
