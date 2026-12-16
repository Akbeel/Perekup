# Перекуп Смартфонов — Android (APK)

Игра (`app/src/main/assets/index.html`) запускается внутри WebView.
Профили хранятся во внутренней памяти приложения (SharedPreferences) + резервная копия,
и попадают в автобэкап Google (вернутся после переустановки).

## Вариант 1 — без компьютера, через GitHub (бесплатно)
1. Создай аккаунт на github.com → New repository (Public или Private).
2. «uploading an existing file» → перетащи ВСЁ содержимое этой папки (включая папку `.github`).
3. Вкладка **Actions** → «Build APK» → дождись зелёной галочки (~3–5 мин).
4. Открой сборку → внизу **Artifacts → Perekup-apk** → скачай zip, внутри `app-release.apk`.
5. На телефоне открой APK → разреши «Установку из неизвестных источников».

## Вариант 2 — Android Studio
1. File → Open → выбери эту папку, дождись синхронизации Gradle.
2. Build → Build App Bundle(s) / APK(s) → Build APK(s).
3. APK: `app/build/outputs/apk/`.

## Обновить игру
Замени `app/src/main/assets/index.html` новой версией и увеличь `versionCode` в `app/build.gradle`.
Профили при обновлении сохраняются (тот же applicationId и тот же ключ подписи).
