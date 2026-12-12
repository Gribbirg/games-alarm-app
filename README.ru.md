# РазБудильник

[![en](https://img.shields.io/badge/lang-en-blue.svg)](README.md)
[![ru](https://img.shields.io/badge/lang-ru-red.svg)](README.ru.md)

Выберите задание для каждого будильника на Android. Если включить несколько игр, при срабатывании будильник выберет одну случайным образом. Пройдите её, чтобы увидеть очки и время. «РазБудильник» начинался как выпускной проект трека «Мобильная разработка» в IT Академии Samsung.

## Возможности

- Ставьте разовые будильники, настраивайте повтор по дням недели и копируйте существующие будильники.
- В ветке `master` доступна 31 [мини-игра](feature/games/), включая арифметику, лабиринт и задания на память. Для каждой игры можно выбрать один из трёх уровней сложности или отключить её.
- Пробуйте игры перед сохранением будильника. Пробные результаты не попадают в рекорды.
- Просматривайте личные результаты и общий рейтинг. Войдите через Google, чтобы поделиться результатом или вручную сохранить будильники в облаке через настройки. **Восстановление из облака заменяет будильники на устройстве.**
- Интерфейс подстраивается под системные цвета на устройствах с поддержкой динамических цветов Material 3. Часть надписей доступна только на русском языке.

## Установка и первая проверка

Скачайте APK из [релизов](https://github.com/Gribbirg/games-alarm-app/releases). В последнем релизе игр может быть меньше, чем в `master`. Текущая версия исходного кода рассчитана на Android 8.0 (API 26) и новее.

Если система запросит разрешения на уведомления и точные будильники, предоставьте их. Поставьте будильник на несколько минут вперёд и включите только «Лабиринт». После сигнала пройдите лабиринт и проверьте очки и время в личных рекордах.

## Сборка и проверки

Понадобятся JDK 17 и Android SDK Platform 37. Выполните команды из корня репозитория. В Windows замените `./gradlew` на `.\gradlew.bat`.

```sh
./gradlew :app:assembleDebug
./gradlew test
./gradlew build
```

Отладочный APK появится в `app/build/outputs/apk/debug/app-debug.apk`. Подключите устройство или запустите эмулятор. Команда `./gradlew :app:installDebug` установит будильник, а `./gradlew :feature:games:demo:installDebug` — отдельное демоприложение. В нём можно выбрать игру и пройти её без настройки будильника.

### Docker

Запустите Docker и выполните команды из корня репозитория. Отладочный APK скопируется в текущий каталог.

```sh
docker build . -t games-alarm-app
docker run -d --name games-alarm-app games-alarm-app sleep infinity
docker cp games-alarm-app:/opt/project/app/build/outputs/apk/debug/app-debug.apk ./games-alarm-app-debug.apk
docker stop games-alarm-app
docker rm games-alarm-app
```

## Скриншоты

<img src="https://github.com/Gribbirg/games-alarm-app/assets/115590353/1a842c82-3be6-4812-a4ce-7ead381bdf88" width="240px" alt="Screenshot" />
<img src="https://github.com/Gribbirg/games-alarm-app/assets/115590353/cdb1ab37-a6c4-4e94-824b-ac1d5c1805c8" width="240px" alt="Screenshot" />
<img src="https://github.com/Gribbirg/games-alarm-app/assets/115590353/33ffa7e6-ae14-4d7f-b9be-020556cbab20" width="240px" alt="Screenshot" />
<img src="https://github.com/Gribbirg/games-alarm-app/assets/115590353/a295d149-216d-441f-8622-35f0281cf1d7" width="240px" alt="Screenshot" />
<img src="https://github.com/Gribbirg/games-alarm-app/assets/115590353/43097668-7527-4440-a98e-a8724dba6a45" width="240px" alt="Screenshot" />
<img src="https://github.com/Gribbirg/games-alarm-app/assets/115590353/6c58916c-bc64-4953-9741-a9c1e148e658" width="240px" alt="Screenshot" />
<img src="https://github.com/Gribbirg/games-alarm-app/assets/115590353/0255233c-5466-4746-bd79-5030e05a34d2" width="240px" alt="Screenshot" />

[Посмотреть видео работы приложения](https://github.com/Gribbirg/games-alarm-app/assets/115590353/b7cd536a-2099-4cb9-a9fc-2116b01fdb30)

## Технологии

Интерфейс использует Kotlin, MVVM, LiveData, корутины, ViewBinding, Material 3 и AndroidX Navigation. Room хранит будильники и результаты, а Android AlarmManager планирует сигналы. Для работы с аккаунтами и облаком используются вход через Google, Firebase Authentication и Firebase Realtime Database.

Версии зависимостей задаёт [каталог версий Gradle](gradle/libs.versions.toml). Ниже приведены основные библиотеки.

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

## Планы

В планах новые игры, друзья и команды, вход по электронной почте, настраиваемый утренний экран с погодой и новостями, а также правила зачёта результатов для защиты от накрутки очков.

## Как внести изменения

Прочитайте [AGENTS.md](AGENTS.md) и [руководство для участников](CONTRIBUTING.md). Создайте тематическую ветку от `master`, добавьте [фрагмент на русском языке](changelogs/README.md) и откройте pull request в `master` для ручного слияния. При выпуске релиза автоматически обновляется [история изменений](CHANGELOG.md).

См. [архитектуру](docs/architecture.md) и [журнал решений](docs/decisions/README.md).

## Разработчики

<a href="https://github.com/Gribbirg/games-alarm-app/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Gribbirg/games-alarm-app" alt="contributor" />
</a>
<a href="https://github.com/aviafaviaf">
  <img src="https://contrib.rocks/image?repo=aviafaviaf/weather" alt="contributor" />
</a>
