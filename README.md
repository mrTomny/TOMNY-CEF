# TOMNY CEF

[Русский](#русский) · [English](#english)

## Русский

Собственные сборки CEF и воспроизводимые изменения Chromium от TOMNY LABS. [English](#english).

### Состояние
На 08.12.2026 первая локальная компиляция Windows x64 Release продолжается. Базовые версии: Chromium 158.0.8127.108, CEF 8127. Готовый проверенный дистрибутив ещё не выпущен. Оптимизации памяти, производительности и приватности — направления будущих экспериментов, а не реализованные свойства.

### Назначение
Получить воспроизводимый движок для Genesis и сторонних приложений. Хранить конфигурации, точечные патчи, сведения о происхождении и результаты испытаний; не копировать весь Chromium в Git.

[Сборка](BUILD.md) · [Архитектура](ARCHITECTURE.md) · [Дорожная карта](ROADMAP.md) · [Контроль релиза](RELEASE_CHECKLIST.md).

Сборщик: [TOMNY CEF Builder](https://github.com/mrTomny/TOMNY-CEF-Builder). Проект независим от upstream; лицензии и права распространения подлежат проверке.

---

## English

Custom Chromium Embedded Framework distributions and reproducible engine patches by TOMNY LABS.

[Русская версия](README_RU.md) · [Build](BUILD.md) · [Roadmap](ROADMAP.md)

**Status: pre-release / first local build in progress (2026-12-08).** No validated binary release is available yet. The initial goal is a Windows x64 Release baseline, not a claim of improved performance or a new rendering engine.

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
