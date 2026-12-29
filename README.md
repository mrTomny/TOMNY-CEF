# TOMNY CEF

[Русский](#русский) · [English](#english)

## Русский

Собственные сборки CEF и воспроизводимые изменения Chromium от TOMNY LABS. [English](#english).

### Состояние
На 29.12.2026 подготовлен и проверен двоичный комплект **TOMNY CEF 0.2.0** для Windows x64 Release (Chromium 158.0.8127.108 / CEF 158.0.0-HEAD.3749).

SDK_minimal и Runtime_client содержат согласованные ABI и ресурсы. Сетевые маршруты, звук, загрузки и интеграция с Genesis развиваются на уровне движка. FFmpeg поставляется отдельной DLL без декодеров H.264/AAC; для проверенных форматов используются системные декодеры Windows Media Foundation. Реальные тесты Genesis: 10/10 локальных медиасценариев, включая 4K, AAC, перемотку и повтор. cefclient и cefsimple загрузили HTTPS в Windows Sandbox (Windows 11 24H2) без флага отключения песочницы.

[Скачать TOMNY CEF 0.2.0 для Windows x64](https://github.com/mrTomny/TOMNY-CEF/releases/download/v0.2.0/TOMNY-CEF-0.2.0-windows-x64.zip). Подробности комплекта, SHA-256, ограничения и статус лицензий: [TOMNY CEF 0.2.0](RELEASE_0.2.0.md). Независимый проект, не официальный выпуск upstream CEF.

### Назначение
Получить воспроизводимый движок для Genesis и сторонних приложений. Хранить конфигурации, точечные патчи, сведения о происхождении и результаты испытаний; не копировать весь Chromium в Git.

[Сборка](BUILD.md) · [Архитектура](ARCHITECTURE.md) · [Дорожная карта](ROADMAP.md) · [Контроль релиза](RELEASE_CHECKLIST.md).

Сборщик: [TOMNY CEF Builder](https://github.com/mrTomny/TOMNY-CEF-Builder). Проект независим от upstream; лицензии и права распространения подлежат проверке.

---

## English

Custom Chromium Embedded Framework distributions and reproducible engine patches by TOMNY LABS.

[Русская версия](README_RU.md) · [Build](BUILD.md) · [Roadmap](ROADMAP.md)

**TOMNY CEF 0.2.0** distribution prepared and tested on December 29, 2026 for Windows x64 Release, Chromium 158.0.8127.108 / CEF 158.0.0-HEAD.3749.

SDK_minimal and Runtime_client carry matching ABI and resources. Engine-level work includes network/audio routing, independent downloads and Genesis integration. FFmpeg is a separate DLL without H.264/AAC decoders; tested formats use Windows Media Foundation system decoders. Genesis passed 10/10 local media scenarios, including 4K, AAC, seek and replay. cefclient and cefsimple loaded HTTPS in Windows Sandbox (Windows 11 24H2) without a sandbox-disabling flag.

[Download TOMNY CEF 0.2.0 for Windows x64](https://github.com/mrTomny/TOMNY-CEF/releases/download/v0.2.0/TOMNY-CEF-0.2.0-windows-x64.zip). See [release information](RELEASE_0.2.0.md) for the package, SHA-256, limitations and licensing status. Independent project, not an official upstream CEF distribution.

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
