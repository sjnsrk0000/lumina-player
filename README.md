# Lumina Player (Android APK)

Готовый Android-проект для автоматической сборки `.apk` через GitHub Actions прямо со смартфона.

## Что уже настроено внутри
- **WebView + HTTPS-сервер ассетов (`WebViewAssetLoader`)** — корректная работа Web Audio API, эквалайзера и сохранения настроек.
- **Нативный мост `AndroidFolderScanner`** — рекурсивное сканирование `/storage/emulated/0/Music` (или любой выбранной папки), чтение ID3-тегов и встроенных обложек MP3.
- **Фоновое воспроизведение (`AudioKeepAliveService`)** — музыка продолжает играть при выключении экрана.
- **Автосборка `.github/workflows/build.yml`** — GitHub сам соберёт `app-debug.apk`.

## Как собрать APK с телефона (5 шагов)
1. Скачай и распакуй этот архив.
2. Скопируй свой готовый `index.html` из чата и замени им файл `app/src/main/assets/index.html`.
3. Создай бесплатный репозиторий на [github.com](https://github.com) и загрузи туда все файлы проекта (включая скрытую папку `.github/workflows/build.yml`).
4. Открой вкладку **Actions** в репозитории и дождись зелёной галочки у **Build Lumina Player APK** (3–5 минут).
5. Нажми на завершённую сборку, внизу в разделе **Artifacts** скачай **LuminaPlayer-APK**, распакуй и установи `app-debug.apk` на Android.
