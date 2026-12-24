# TOMNY CEF

[Русский](#русский) · [English](#english)

## Русский

Собственные сборки CEF и воспроизводимые изменения Chromium от TOMNY LABS. [English](#english).

### Состояние
На 24.12.2026 текущая контрольная точка — **TOMNY CEF 0.2.0 Package 15** (Windows x64 Release, Chromium 158.0.8127.108 / CEF 8127). Комплект SDK_minimal и Runtime_client собран локально. Манифест проверен 1250/1250 файлов; два холодных запуска примеров прошли. Интеграция в тестовый Genesis подтверждена, в том числе пять успешных обновлений YouTube через VPN и совместная работа VPN + DNS.

В 0.2.0 развиваются независимые профили, сетевой адаптер профиля, маршруты VPN/DNS профилей и вкладок, независимые загрузки и аудио. Package 15 устраняет конкретную регрессию `ERR_ABORTED (-3)` при обновлении страницы; проверка локального потока, запросов Service Worker и возврата маршрута прошла. Полная сетевая, медиа- и релизная приёмка не завершена; оптимизации скорости и ресурсов не объявляются без измерений.

Репозиторий остаётся приватным; исходные патчи и комплект двигателя ещё не экспортированы в него полностью. Публичного выпуска нет, лицензионная проверка обязательна. [Состояние проверки](TESTING.md) · [Манифест](BUILD_MANIFEST.json).

### Назначение
Получить воспроизводимый движок для Genesis и сторонних приложений. Хранить конфигурации, точечные патчи, сведения о происхождении и результаты испытаний; не копировать весь Chromium в Git.

[Сборка](BUILD.md) · [Архитектура](ARCHITECTURE.md) · [Дорожная карта](ROADMAP.md) · [Контроль релиза](RELEASE_CHECKLIST.md).

Сборщик: [TOMNY CEF Builder](https://github.com/mrTomny/TOMNY-CEF-Builder). Проект независим от upstream; лицензии и права распространения подлежат проверке.

---

## English

Custom Chromium Embedded Framework distributions and reproducible engine patches by TOMNY LABS.

[Русская версия](README_RU.md) · [Build](BUILD.md) · [Roadmap](ROADMAP.md)

**Development checkpoint: TOMNY CEF 0.2.0 Package 15 (2026-12-24).** Windows x64 Release, Chromium 158.0.8127.108 / CEF 8127. SDK_minimal and Runtime_client were built locally, 1250/1250 manifest entries verified, two cold-start runtime checks passed, and integration in the Genesis test build confirmed. The author verified five successful YouTube reloads over VPN and simultaneous VPN/DNS.

Development focuses on independent profile network adapters, VPN/DNS profile and tab routing, independent downloads and audio. Package 15 addresses the reproducible ERR_ABORTED (-3) reload regression; local streaming, Service Worker requests and route restoration checks passed. Complete network, media and release acceptance is pending. No performance or blanket security claims.

This repository remains private; reviewed source patches and the distribution have not been fully exported here. There is no public binary release; licensing review is required. See [testing](TESTING.md) and [manifest](BUILD_MANIFEST.json).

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
