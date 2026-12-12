# Alarm with games

[![en](https://img.shields.io/badge/lang-en-blue.svg)](README.md)
[![ru](https://img.shields.io/badge/lang-ru-red.svg)](README.ru.md)

Pick a challenge for each Android alarm. If you enable several games, the app chooses one at random when the alarm rings. Finish it to see your score and time. This project began as a graduation project for the Mobile Development track at Samsung IT Academy.

## Features

- Set one-time or weekly alarms, choose weekdays and copy existing alarms.
- Choose from 31 [mini-games](feature/games/) on `master`, including arithmetic, mazes and memory puzzles. Set each game to one of three difficulty levels or disable it.
- Try games before saving an alarm. Practice scores stay out of your records.
- Review your personal results and compare scores on the shared leaderboard. Sign in with Google to share a result or manually back up alarms in Settings. **Restoring a backup replaces the alarms on the device.**
- Use system colors on devices that support Material 3 dynamic colors. Some interface text is in Russian.

## Install and try it

Download an APK from [Releases](https://github.com/Gribbirg/games-alarm-app/releases). The latest release may include fewer games than `master`. The app on this branch runs on Android 8.0 (API 26) or later.

To check the full flow, allow notifications and exact alarms when prompted. Set an alarm a few minutes ahead with only the maze enabled. Complete the maze when the alarm rings, then check your score and time in personal records.

## Build and check

Use JDK 17 and Android SDK Platform 37. Run the wrapper from the repository root. On Windows, replace `./gradlew` with `.\gradlew.bat`.

```sh
./gradlew :app:assembleDebug
./gradlew test
./gradlew build
```

The debug APK is at `app/build/outputs/apk/debug/app-debug.apk`. With a device or emulator connected, use `./gradlew :app:installDebug` to install the alarm app or `./gradlew :feature:games:demo:installDebug` to install the standalone game picker. Open the demo to try a game without scheduling an alarm.

### Docker

Start Docker, then run these commands from the repository root to copy the debug APK into the current directory.

```sh
docker build . -t games-alarm-app
docker run -d --name games-alarm-app games-alarm-app sleep infinity
docker cp games-alarm-app:/opt/project/app/build/outputs/apk/debug/app-debug.apk ./games-alarm-app-debug.apk
docker stop games-alarm-app
docker rm games-alarm-app
```

## Screenshots

<img src="https://github.com/Gribbirg/games-alarm-app/assets/115590353/1a842c82-3be6-4812-a4ce-7ead381bdf88" width="240px" alt="Screenshot" />
<img src="https://github.com/Gribbirg/games-alarm-app/assets/115590353/cdb1ab37-a6c4-4e94-824b-ac1d5c1805c8" width="240px" alt="Screenshot" />
<img src="https://github.com/Gribbirg/games-alarm-app/assets/115590353/33ffa7e6-ae14-4d7f-b9be-020556cbab20" width="240px" alt="Screenshot" />
<img src="https://github.com/Gribbirg/games-alarm-app/assets/115590353/a295d149-216d-441f-8622-35f0281cf1d7" width="240px" alt="Screenshot" />
<img src="https://github.com/Gribbirg/games-alarm-app/assets/115590353/43097668-7527-4440-a98e-a8724dba6a45" width="240px" alt="Screenshot" />
<img src="https://github.com/Gribbirg/games-alarm-app/assets/115590353/6c58916c-bc64-4953-9741-a9c1e148e658" width="240px" alt="Screenshot" />
<img src="https://github.com/Gribbirg/games-alarm-app/assets/115590353/0255233c-5466-4746-bd79-5030e05a34d2" width="240px" alt="Screenshot" />

[Watch the demo video](https://github.com/Gribbirg/games-alarm-app/assets/115590353/b7cd536a-2099-4cb9-a9fc-2116b01fdb30)

## Technology

Kotlin, MVVM, LiveData, coroutines, ViewBinding, Material 3 and AndroidX Navigation power the UI. Room stores alarms and scores. Android AlarmManager schedules alarms. Google sign-in, Firebase Authentication and Firebase Realtime Database support accounts and cloud features.

The [Gradle version catalog](gradle/libs.versions.toml) defines dependency versions. Key entries include the following.

```toml
appcompat = "1.7.1"
constraintlayout = "2.2.1"
coreKtx = "1.19.0"
coroutines = "1.11.0"
firebaseBom = "34.15.0"
glide = "5.0.9"
lifecycle = "2.11.0"
material = "1.12.0"
navigation = "2.9.8"
playServicesAuth = "21.3.0"
room = "2.8.4"
```

## Roadmap

Plans include more games, friends and teams, email sign-in, a customizable morning screen with weather and news, and scoring rules to discourage repeated point farming.

## Contributing

Read [AGENTS.md](AGENTS.md) and [Contributing](CONTRIBUTING.md). Start a topic branch from `master`, add a [Russian changelog fragment](changelogs/README.md) and open a pull request against `master` for manual merge. The release workflow updates the [changelog](CHANGELOG.md).

See the [architecture](docs/architecture.md) and [decision log](docs/decisions/README.md).

## Contributors

<a href="https://github.com/Gribbirg/games-alarm-app/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Gribbirg/games-alarm-app" alt="contributor" />
</a>
<a href="https://github.com/aviafaviaf">
  <img src="https://contrib.rocks/image?repo=aviafaviaf/weather" alt="contributor" />
</a>
