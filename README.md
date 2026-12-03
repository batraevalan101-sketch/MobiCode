# MobiCode

Автономный кодинг-агент в Android-приложении. Вводишь API-ключ, пишешь задачу, агент сам читает и правит файлы и запускает команды в рабочей папке.

## Сборка

Нужны JDK 17 и Android SDK.

Через Android Studio: File → Open → папка MobiCode → дождаться Gradle Sync → Run.

Через консоль (в корне проекта, в `local.properties` должен быть `sdk.dir=<путь к Android SDK>`):

    gradle wrapper --gradle-version 8.9
    ./gradlew assembleDebug        (Windows: gradlew.bat assembleDebug)

APK: `app/build/outputs/apk/debug/app-debug.apk`

Сборка без своего ПК: залей проект в репозиторий на GitHub. Workflow `.github/workflows/build.yml` соберёт debug-APK, он появится в Actions → последний запуск → Artifacts → MobiCode-debug-apk. Debug-APK подписан отладочным ключом и ставится на телефон напрямую.

Версии библиотек лежат в одном месте: `gradle/libs.versions.toml`. Они не проверялись на актуальность, при ошибке синхронизации подними их в Android Studio.

## Структура

- `Agent.kt`: цикл агента (запрос к модели, вызов инструментов, результаты обратно в модель), до 40 шагов за задачу.
- `Llm.kt`: клиент OpenAI-совместимого `/chat/completions` с tool calling.
- `Tools.kt`: `list_dir`, `read_file`, `write_file`, `edit_file`, `grep`, `bash`; пути ограничены рабочей папкой.
- `MainActivity.kt`: чат и экран настроек на Compose.
- `Prefs.kt`: ключ, Base URL, модель, рабочая папка.

## Рабочая папка

По умолчанию `Android/data/com.mobicode.agent/files/workspace` (видна по USB, разрешений не нужно). Чтобы работать, например, в `/storage/emulated/0/Projects`, впиши путь в настройках и нажми «Выдать доступ ко всем файлам».

## Что не сделано

Нет стриминга ответа, нет подтверждения опасных действий, нет нативного провайдера Anthropic (через OpenRouter модели Claude доступны), ключ хранится в приватных SharedPreferences без Keystore.
