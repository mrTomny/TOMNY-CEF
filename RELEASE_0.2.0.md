# TOMNY CEF 0.2.0 — Windows x64

[Русский](#русский) · [English](#english)

## Русский

Независимый двоичный комплект CEF на Chromium 158.0.8127.108, CEF 158.0.0-HEAD.3749. Включает Runtime_client (cefclient и cefsimple), SDK_minimal, уведомления зависимостей, лицензии и соответствующие исходники изменённого FFmpeg. 

- FFmpeg не содержит декодеров H.264/AAC; поддерживаемые профили H.264 и AAC-LC воспроизводятся системными декодерами Windows Media Foundation. Доступность зависит от установленной Windows и её мультимедийных компонентов.
- Проверены 10/10 локальных медиасценариев Genesis, включая 4K H.264, AAC, перемотку и повтор; потеря кадров на OBS 1080p варьировалась. Это не гарантия всех кодеков, профилей либо производительности.
- Оба примера CEF загрузили HTTPS в чистой Windows 11 24H2 в Windows Sandbox. Скрипты запуска готовят разрешения файлов; флаг отключения sandbox не применялся. Полный аудит фактических политик изоляции и сборка стороннего SDK-примера на чистой Windows отдельно не завершены.
- Точные GN-уведомления и соответствующие исходники FFmpeg включены. Проект не заявляет юридическую гарантию патентной лицензии при использовании Windows Media Foundation; разъяснение условий распространения ожидается. [Проверка лицензий](LICENSE_REVIEW.md).

**Архив релиза:** `TOMNY-CEF-0.2.0-windows-x64.zip` (705 270 450 байт). SHA-256:

`90ef87990489f1a1550631fd722b111cdc900adc527a9ecd2983783abc457df1`

1269 файлов сверены по хешам; вместе с манифестом и SHA256SUMS — 1271 запись. [Скачать архив релиза](https://github.com/mrTomny/TOMNY-CEF/releases/download/v0.2.0/TOMNY-CEF-0.2.0-windows-x64.zip). Размер и SHA-256 подтверждены GitHub при загрузке. 

## English

Independent binary CEF distribution based on Chromium 158.0.8127.108 / CEF 158.0.0-HEAD.3749. Contains Runtime_client (cefclient and cefsimple), SDK_minimal, dependency notices, licenses, and corresponding modified FFmpeg source.

- No H.264/AAC decoders are present in FFmpeg. Supported H.264 profiles and AAC-LC use Windows Media Foundation system decoders, subject to the installed Windows media components.
- 10/10 Genesis local media scenarios passed, including 4K H.264, AAC, seek and replay. OBS 1080p frame drops varied; comprehensive codec/profile and performance coverage is not claimed.
- Both samples loaded HTTPS in clean Windows 11 24H2 Windows Sandbox. Launcher scripts prepare file access permissions without passing a sandbox-disable flag. Full effective isolation policy auditing and a clean-Windows external SDK consumer build remain unverified.
- Exact GN notices and corresponding FFmpeg source are included. No patent licensing guarantee for Windows Media Foundation integration is asserted; clarification of distribution terms is pending. See [license review](LICENSE_REVIEW.md).

**Release archive:** `TOMNY-CEF-0.2.0-windows-x64.zip` (705,270,450 bytes). SHA-256:

`90ef87990489f1a1550631fd722b111cdc900adc527a9ecd2983783abc457df1`

1269 payload file hashes verified; 1271 entries including manifest and SHA256SUMS. [Download the release archive](https://github.com/mrTomny/TOMNY-CEF/releases/download/v0.2.0/TOMNY-CEF-0.2.0-windows-x64.zip). GitHub confirmed the size and SHA-256 after upload.
