# SmartAlarm architecture

## Entry points and module boundaries

[`App.onCreate`](../app/src/main/java/com/example/smartalarm/App.kt) creates the notification channel, applies dynamic colors where supported and registers `GamesActivity` with `AlarmScreenRouter`. This lets `:core:alarm` launch the correct activity without importing classes from `:app`.

The [app manifest](../app/src/main/AndroidManifest.xml) declares the activity hosts. [Shared navigation resources](../core/ui/src/main/res/navigation/) define two flows.

| Host | Graph | Entry and purpose |
| --- | --- | --- |
| `MainActivity` | `nav_graph.xml` | Alarm list, editing, game previews, records, profile and settings |
| `GamesActivity` | `nav_game_graph.xml` | Alarm-triggered game selection, play and result |

[`:app`](../app/build.gradle.kts) packages the feature modules. Fragments use ViewBinding and observe LiveData from ViewModels. ViewModels construct repositories and launch coroutines. [`:core:data`](../core/data/src/main/java/com/example/smartalarm/core/data/) owns Room, account access and Firebase. Shared resources and navigation IDs live in `:core:ui`. Navigation XML resolves game fragments by class name at runtime, so the [game selection and result screens](../feature/games/src/main/java/com/example/smartalarm/feature/games/) need no Gradle dependency on individual games.

## From alarm to record

1. In [`:feature:alarms`](../feature/alarms/), `AddAlarmFragmentViewModel` coordinates Room writes through `AlarmDbRepository` and scheduling through `AlarmCreateRepository`. The latter calls `AlarmManager.setExactAndAllowWhileIdle` with a broadcast pending intent.
2. [`AlarmReceiver`](../core/alarm/src/main/java/com/example/smartalarm/core/alarm/AlarmReceiver.kt) posts the alarm notification, opens the registered activity and starts audio. Keep the sender and receiver in sync through `AlarmIntentKeys`.
3. `LoadGameFragment` stops vibration and audio. `LoadGameViewModel` looks up the alarm by ID and randomly picks an enabled entry in `gamesList`. Zero disables a game. Values 1–3 specify difficulty. An empty selection routes straight to the result screen without a game score.
4. A completed game supplies `game id`, `score` and `time`. `GameResultFragment` calls `GameResultViewModel.setGameResult` only for a real game with a game ID and `test=false`. The repository updates the alarm, retains the top 100 local records by score and updates the best result for the game. The ViewModel reschedules repeating alarms (`activateDate == null`) and removes completed one-time alarms.
5. [`RecordsFragmentViewModel`](../feature/records/src/main/java/com/example/smartalarm/feature/records/RecordsFragmentViewModel.kt) loads personal results from Room and shared rankings from Firebase Realtime Database. Sharing a result requires a signed-in account. [Settings](../feature/settings/) handles explicit backup and restore. Restoring cancels and replaces local alarms before scheduling the imported alarms.

## Game and storage invariants

Keep [`ALL_GAMES`](../core/data/src/main/java/com/example/smartalarm/core/data/constants/AllGamesData.kt) IDs consecutive starting at 1. The game at index `i` has ID `i + 1`. **Changing the catalog size clears local alarms, game selections and records on database open.** [`AlarmsDB`](../core/data/src/main/java/com/example/smartalarm/core/data/db/AlarmsDB.kt) also enables destructive fallback for missing Room migrations. Review both paths before shipping changes that affect stored data.

For each game, wire the module into [Gradle settings](../settings.gradle.kts), the app, both navigation graphs, `GameChoiceFragment` and `LoadGameFragment`. Keep the exact argument names, including spaces in `alarm id`, `start time` and `music path`. Follow [the game contract](../.claude/rules/games.md) for pause, resume, inactivity and result handling. Register the same game in the [standalone demo](../feature/games/demo/) and its navigation graph. The demo reuses game actions with alternate destinations and ships as a separate APK.

## Verification

- Run `./gradlew test` for JVM tests or `./gradlew :feature:games:maze:testDebugUnitTest` for the maze module. [MazeTest](../feature/games/maze/src/test/java/com/example/smartalarm/feature/games/maze/MazeTest.kt) checks reachability and passage count.
- Run `./gradlew assembleDebug` to build both apps. On a device, preview a game and confirm it creates no record. Then complete a scheduled alarm with that game and check the new personal score and the next occurrence of a repeating alarm.
- When changing records, switch between local and shared tabs while a network response is pending. Check that the selected tab still owns both the list and the empty state after the response arrives.

Record design choices and trade-offs in the [decision log](decisions/README.md).
