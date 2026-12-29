# TOMNY CEF

Собственные сборки CEF и воспроизводимые изменения Chromium от TOMNY LABS. [English](README.md#english).

## Состояние
На 29.12.2026 подготовлен и проверен двоичный комплект **TOMNY CEF 0.2.0** для Windows x64 Release (Chromium 158.0.8127.108 / CEF 158.0.0-HEAD.3749).

SDK_minimal и Runtime_client содержат согласованные ABI и ресурсы. Сетевые маршруты, звук, загрузки и интеграция с Genesis развиваются на уровне движка. FFmpeg поставляется отдельной DLL без декодеров H.264/AAC; для проверенных форматов используются системные декодеры Windows Media Foundation. Реальные тесты Genesis: 10/10 локальных медиасценариев, включая 4K, AAC, перемотку и повтор. cefclient и cefsimple загрузили HTTPS в Windows Sandbox (Windows 11 24H2) без флага отключения песочницы.

[Скачать TOMNY CEF 0.2.0 для Windows x64](https://github.com/mrTomny/TOMNY-CEF/releases/download/v0.2.0/TOMNY-CEF-0.2.0-windows-x64.zip). Подробности комплекта, SHA-256, ограничения и статус лицензий: [TOMNY CEF 0.2.0](RELEASE_0.2.0.md). Независимый проект, не официальный выпуск upstream CEF.

## Назначение
Получить воспроизводимый движок для Genesis и сторонних приложений. Хранить конфигурации, точечные патчи, сведения о происхождении и результаты испытаний; не копировать весь Chromium в Git.

[Сборка](BUILD.md) · [Архитектура](ARCHITECTURE.md) · [Дорожная карта](ROADMAP.md) · [Контроль релиза](RELEASE_CHECKLIST.md).

Сборщик: [TOMNY CEF Builder](https://github.com/mrTomny/TOMNY-CEF-Builder). Проект независим от upstream; лицензии и права распространения подлежат проверке.

[Полный двуязычный каталог документации](README.md#документация--documentation).

**Языки / Languages:** RU и EN равноправны; обновлять оба раздела одновременно. / Russian and English have equal standing; update both sections together.
