# История изменений / Changelog

[Русский](#русский) · [English](#english)

## Русский

### Не выпущено / Unreleased
- 08.12.2026: создана документация приватного репозитория и черновик манифеста.
- 08–24.12.2026: локальные сборки 0.1.0 и 0.2.0, отработка инкрементального цикла через Builder, SDK/Runtime и проверки интеграции Genesis.
- 24.12.2026: Package 15, локальная сборка и упаковка engine-only поверх Package 14. Исправлена регрессия ERR_ABORTED (-3) при обновлении через VPN. 1250/1250 файлов манифеста, три локальных сценария по 18 проверок (один после повтора), пользовательские 5/5 F5 и VPN + DNS.
- 27.12.2026: кандидат 0.2.0 (внутренний Package 32): отдельная FFmpeg DLL, полный SDK_minimal и Runtime_client, 1254/1254 файлов, два холодных запуска, интеграция менеджера паролей Chromium в Genesis, автор подтвердил MP4/WebM. Изменённый исходник FFmpeg собран отдельно; штатная загрузка новой DLL исходным libcef подтверждена. Публичный выпуск не опубликован.
- Сообщалось об исправлении локали и двух обновлениях эталонов MIDL. Патчи и полная проверка ещё не импортированы.

Нет опубликованных релизов, бинарных файлов в Git или результатов сравнительных бенчмарков. Для каждого релиза фиксировать ревизии upstream, исправления безопасности, хеши патчей и проверку.

---

## English

### Unreleased
- 2026-12-08: initialize private repository documentation and draft baseline manifest.
- December 8–24: local 0.1.0 and 0.2.0 builds, incremental Builder workflow, SDK/Runtime packaging and Genesis integration checks.
- December 24: Package 15, engine-only package over Package 14. Fixed the VPN refresh ERR_ABORTED (-3) regression. Manifest 1250/1250 files, three local scenarios of 18 checks (one rerun), five successful author reloads and VPN + DNS.
- December 27: 0.2.0 candidate (internal Package 32): separate FFmpeg DLL, SDK_minimal and Runtime_client, 1254/1254 manifest files, two cold launches, Chromium password manager integration in Genesis, author-confirmed MP4/WebM. Modified FFmpeg source compiled separately; original libcef loaded replacement DLL normally. No public release yet.
- Local Windows locale workaround and two MIDL baseline updates reported during retries; patch files and complete verification not yet imported.

No public release, committed binaries or comparative benchmark claims yet. Record upstream revisions, security fixes, patch hashes and validation for every future release.
