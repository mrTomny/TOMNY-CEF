# Проверка лицензий / License review

[Русский](#русский) · [English](#english)

## Русский

**Статус: ожидает решения владельца и проверки прав распространения.**

Единая лицензия проекта не выбрана. Отсутствие LICENSE не предоставляет права публичного использования. Сторонний код сохраняет исходные лицензии; перелицензирование дерева не подразумевается.

Для 0.2.0: [CEF](licenses/CEF-LICENSE.txt), [Chromium](licenses/Chromium-LICENSE.txt), [FFmpeg LGPL 2.1](licenses/FFmpeg-LGPL-2.1.txt) и [FFmpeg LICENSE.md](licenses/FFmpeg-LICENSE.md) сохранены как исходные тексты. Они не заменяют полный комплект уведомлений Chromium, соответствующие исходники и конфигурацию сборки. Локально сформированы Windows credits/notice (485 записей) и архив точного FFmpeg commit 42a2a7a2b2ceb0b1554af1e99a8cdaae189404bb; комплект ещё не опубликован. Отдельная изменённая DLL действительно загружается оригинальным CEF, но полный релизный и патентный аудит, включая proprietary_codecs и графические redistributables, остаётся открытым. Не применять GPL к собственному коду без отдельного выбора.

Перед публикацией: инвентаризировать собственный и сторонний код, проверить условия, уведомления, обязательства по исходникам/предложению их получения, правила компонентов Microsoft и мультимедиа; согласовать лицензию собственного кода с владельцем, документировать исключения и проверить содержимое каждого пакета. Сохранять исходные лицензии. Это не юридическое разрешение на распространение.

---

## English

Status: **PENDING OWNER DECISION / REDISTRIBUTION REVIEW**.

No project-wide license is selected. The absence of a LICENSE file does not grant public reuse rights. Existing upstream code remains under its respective licenses; no blanket relicensing is intended.

For 0.2.0, original texts for [CEF](licenses/CEF-LICENSE.txt), [Chromium](licenses/Chromium-LICENSE.txt), [FFmpeg LGPL 2.1](licenses/FFmpeg-LGPL-2.1.txt) and [FFmpeg LICENSE.md](licenses/FFmpeg-LICENSE.md) are retained. They do not replace complete Chromium notices or corresponding source/build materials. Local Windows credits/notices (485 entries) and an archive of exact FFmpeg commit 42a2a7a2b2ceb0b1554af1e99a8cdaae189404bb were generated, not published. Original CEF loads a separately modified FFmpeg DLL; full release and patent review, including proprietary codecs and graphics redistributables, remains open. No GPL license is declared for owned code without a separate decision.

Before public distribution: inventory authored and third-party files, verify exact upstream terms, notices and any source/offer obligations, check Microsoft redistributables and applicable media restrictions, select a license for owned code with owner approval, document exceptions and review release contents. Keep original license files intact. Review each distinct package. This document is not legal clearance.

## Уточнение для 0.2.0 / Update for 0.2.0 (2026-12-29)

Отдельная FFmpeg DLL не содержит декодеров H.264/AAC. Соответствующие исходники FFmpeg с SHA-256 `42acce1649752234ff41691d652bce83757863ffbd89f7645b6c893e4ebce206` и точные GN-уведомления включены в двоичный архив. Декодирование поддерживаемых форматов выполняют компоненты Windows Media Foundation. Владелец одобрил выпуск этой конфигурации; разъяснение лицензионных условий системных декодеров ещё ожидается. Это не заявление об отсутствии патентных обязательств. См. [информацию о релизе](RELEASE_0.2.0.md).

The separate FFmpeg DLL excludes H.264/AAC decoders. Corresponding FFmpeg source and exact GN notices are included in the release archive. Supported formats use Windows Media Foundation system decoders. The project owner approved distribution of this configuration; clarification of patent terms for system-decoder use is still pending. No patent clearance is asserted. See [release information](RELEASE_0.2.0.md).
