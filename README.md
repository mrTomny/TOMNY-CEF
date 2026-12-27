# TOMNY CEF

[Русский](#русский) · [English](#english)

## Русский

Собственные сборки CEF и воспроизводимые изменения Chromium от TOMNY LABS. [English](#english).

### Состояние
На 27.12.2026 готовится выпуск **TOMNY CEF 0.2.0** для Windows x64 Release (Chromium 158.0.8127.108 / CEF 158.0.0-HEAD.3749). Внутренняя контрольная точка Package 32: SDK_minimal и Runtime_client успешно собраны и упакованы; 1254/1254 записей манифеста независимо сверены, два холодных запуска успешны. Код выпуска ещё не опубликован.

Движок реализует независимые настройки сети и звука профилей, маршруты VPN/DNS отдельных вкладок и независимые загрузки. На Package 15 исправлена регрессия F5 через VPN (`ERR_ABORTED (-3)`); автор подтвердил пять успешных обновлений YouTube из пяти и VPN + DNS. В актуальном Genesis используется штатный менеджер паролей Chromium с интерфейсом Genesis; подтверждены пользовательские сценарии. FFmpeg вынесен в DLL: автор проверил MP4 и WebM. Изменённый исходник FFmpeg успешно перекомпилирован и перелинкован отдельно; неизменённый libcef.dll штатно загрузил модифицированную DLL в изолированном тесте. Отдельное воспроизведение с альтернативной DLL и полная проверка лицензий ещё не завершены.

Репозиторий приватный; полные патчи и комплект не экспортированы. Публичный выпуск, распространение бинарников и лицензионное решение остаются отдельными этапами. [Результаты](TESTING.md) · [Манифест](BUILD_MANIFEST.json).

### Назначение
Получить воспроизводимый движок для Genesis и сторонних приложений. Хранить конфигурации, точечные патчи, сведения о происхождении и результаты испытаний; не копировать весь Chromium в Git.

[Сборка](BUILD.md) · [Архитектура](ARCHITECTURE.md) · [Дорожная карта](ROADMAP.md) · [Контроль релиза](RELEASE_CHECKLIST.md).

Сборщик: [TOMNY CEF Builder](https://github.com/mrTomny/TOMNY-CEF-Builder). Проект независим от upstream; лицензии и права распространения подлежат проверке.

---

## English

Custom Chromium Embedded Framework distributions and reproducible engine patches by TOMNY LABS.

[Русская версия](README_RU.md) · [Build](BUILD.md) · [Roadmap](ROADMAP.md)

**TOMNY CEF 0.2.0 release candidate (2026-12-27).** Windows x64 Release, Chromium 158.0.8127.108 / CEF 158.0.0-HEAD.3749. Internal checkpoint Package 32: SDK_minimal and Runtime_client compiled and packaged; 1254/1254 manifest entries independently verified, two cold starts passed. No public binary release yet.

Engine-level features include independent profile network and audio settings, per-tab VPN/DNS routing, and independent downloads. Package 15 corrected the VPN reload ERR_ABORTED (-3) regression; the author confirmed five successful YouTube reloads and simultaneous VPN/DNS. Current Genesis uses Chromium's native password manager with Genesis styling; author-confirmed real-site scenarios worked. FFmpeg is a separate DLL; original MP4 and WebM playback was verified by the author. A modified FFmpeg source file was compiled and relinked separately; unchanged libcef.dll loaded the modified DLL normally in an isolated test. Playback using the alternative DLL and full licensing acceptance remain pending.

This repository remains private; reviewed source patches and the distribution have not been fully exported. Public binary distribution and licensing approval are separate steps. See [testing](TESTING.md) and [manifest](BUILD_MANIFEST.json).

The companion [TOMNY CEF Builder](https://github.com/mrTomny/TOMNY-CEF-Builder) manages the build lifecycle. This repository will contain engine-specific configuration, reviewable patches, provenance, test evidence and release metadata. Upstream Chromium and CEF are not vendored here.

Initial baseline: Chromium 158.0.8127.108, CEF branch 8127. See [manifest](BUILD_MANIFEST.json) for pinned revisions and unresolved verification items.

Before distributing binaries: successful compilation, official CEF packaging, clean Windows validation, Genesis integration, license and redistribution review, checksums. See [release checklist](RELEASE_CHECKLIST.md).

Upstream: [CEF](https://github.com/chromiumembedded/cef), [Chromium](https://chromium.googlesource.com/chromium/src/). Independent project, not affiliated with upstream maintainers. Licensing review is pending; no new blanket license is asserted.

## Документация / Documentation

| Русский | English |
|---|---|
| [Архитектура](ARCHITECTURE.md#русский) | [Architecture](ARCHITECTURE.md#english) |
| [Сборка](BUILD.md#русский) | [Build](BUILD.md#english) |
| [Инструкции для агентов](AGENTS.md#русский) | [Agent instructions](AGENTS.md#english) |
| [История изменений](CHANGELOG.md#русский) | [Changelog](CHANGELOG.md#english) |
| [Участие в разработке](CONTRIBUTING.md#русский) | [Contributing](CONTRIBUTING.md#english) |
| [Проверка лицензий](LICENSE_REVIEW.md#русский) | [License review](LICENSE_REVIEW.md#english) |
| [Контроль релиза](RELEASE_CHECKLIST.md#русский) | [Release checklist](RELEASE_CHECKLIST.md#english) |
| [Дорожная карта](ROADMAP.md#русский) | [Roadmap](ROADMAP.md#english) |
| [Безопасность](SECURITY.md#русский) | [Security](SECURITY.md#english) |
| [Тестирование](TESTING.md#русский) | [Testing](TESTING.md#english) |
| [Сторонние компоненты](THIRD_PARTY_NOTICES.md#русский) | [Third-party notices](THIRD_PARTY_NOTICES.md#english) |

**Языки / Languages:** RU и EN равноправны; обновлять оба раздела одновременно. / Russian and English have equal standing; update both sections together.
