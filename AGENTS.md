# AGENTS.md — all-hands-shell (Android-оболочка All Hands)

Инструкции для ИИ-агента (OpenCode, Claude Code и т.п.). Это близнец tap-shell (DEEIX-RU),
но для OpenHands Cloud. Общий каркас тот же; отличия — только ниже.

## Что это

APK-обёртка (WebView) для сайта `https://app.all-hands.dev/canvas/conversations` (OpenHands).
В отличие от tap-shell, здесь нельзя пускать «только один хост»: вход в OpenHands идёт не
логином/паролем, а через Keycloak `auth.app.all-hands.dev` с провайдерами
GitHub/GitLab/Bitbucket/Azure/SSO и reCAPTCHA. Поэтому внутри WebView разрешены:

- любой поддомен `*.all-hands.dev` (сам сайт, Keycloak, бэкенды) — `isAllHandsHost`;
- хосты провайдеров входа: `github.com`, `gitlab.com`, `bitbucket.org`,
  `login.microsoftonline.com`, `www.google.com`, `www.gstatic.com` — `AUTH_HOSTS`.

Остальные внешние ссылки (main frame) открываются в обычном браузере через `ACTION_VIEW`,
а не блокируются молча. Скачивания — только с `*.all-hands.dev`.

- Весь код — один `app/src/main/java/online/teamdream/all_hands_shell/MainActivity.java` и разметка `app/src/main/res/layout/activity_main.xml`.
- Две плавающие круглые кнопки вверху по краям: «Обновить» (`web.reload`, слева) и «Полный экран» (справа).
  Позицию под логотип сайта не подгоняли — у OpenHands шапка другая, кнопки просто поверх страницы.
- Окно edge-to-edge (`setDecorFitsSystemWindows(false)`), отступы под вырез камеры и клавиатуру считаются вручную через insets.
- Pull-to-refresh сознательно нет: мешает прокрутке.
- Иконка: `icon.png` в корне (`tools/make_icons.py` делает mipmap; без `icon.png` сборка берёт иконку с сайта через `tools/fetch_icon.py`). Сейчас в корне лежит `android-chrome-512x512.png` с сайта.
- Подпись: фиксированный `app/debug.keystore` (тот же файл, что в tap-shell), чтобы новые APK ставились поверх старых. Только для личного использования — не менять ключ, иначе придётся удалять приложение.

## Сборка

- Android SDK в облачной среде агента обычно нет — собирает GitHub Actions (`.github/workflows/build.yml`, Gradle 8.7, Java 17).
- Push в `main` → сборка → APK публикуется в релиз `latest` (старый релиз удаляется) с именем `all-hands-<версия>.apk` и заголовком «All Hands <версия>».
- Пробная сборка ветки (без публикации релиза): `gh workflow run build.yml --ref <ветка>`, APK — в Artifacts запуска.

## Правила

1. **Версия.** При каждом изменении поднимать `versionName` в `app/build.gradle.kts` (сейчас `1.0`, следующая `1.1`) и называть версию в ответе. `versionCode` ставится сам из номера запуска.
2. **Слияние без согласия.** PR → пробная сборка ветки зелёная → сразу squash merge → дождаться релиза → прислать ссылку на APK с версией.
3. Общаться по-русски и просто.
4. Репозиторий публичный: никаких ключей, паролей и личных данных.

## История

- 1.0 — первая версия: оболочка для OpenHands, вход через Keycloak/провайдеров внутри WebView.
