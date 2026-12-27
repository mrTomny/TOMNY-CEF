# Сборка / Build

[Русский](#русский) · [English](#english)

## Русский

В локальной среде с TOMNY CEF Builder собран Package 32 (27.12.2026), кандидат выпуска 0.2.0. Последний цикл: инкрементальная сборка libcef.dll и отдельной ffmpeg.dll; автоматический выбор engine и упаковка полного SDK_minimal/Runtime_client на основании Package 31. В этом приватном репозитории пока нет полного импортированного проверенного рецепта и соответствующих патчей.

1. Выбрать CEF/Chromium из BUILD_MANIFEST.json, проверить совместимость и ревизию depot_tools.
2. Установить совместимые Windows SDK и Visual Studio, записать версии. Использовать [штатную автоматизацию CEF](https://github.com/chromiumembedded/cef/wiki/AutomatedBuildSetup) в изолированном пространстве.
3. Записать фактические GN args, архитектуру, патчи, хеши и происхождение. Проверить локаль/MIDL, не отключать sandbox и проверки.
4. Собрать Release x64, сохраняя промежуточные результаты. Проверить код выхода, libcef.dll и выбранные примеры.
5. Использовать make_distrib выбранной ревизии с документированными параметрами. Упаковать minimal/client по применимости; не заявлять Debug/символы, если их не собирали.
6. Проверить извлечённые пакеты в чистой Windows, интеграцию Genesis, лицензии и хеши. Следовать RELEASE_CHECKLIST.md.

Не удалять и не переносить активное пространство. Точные команды, GN args и проверенные патчи ожидают импорта.

---

## English

Package 32 was built locally using TOMNY CEF Builder on December 27, as the 0.2.0 candidate: incremental libcef.dll and separate ffmpeg.dll compilation followed by full SDK_minimal/Runtime_client packaging using Package 31 as the base. This private repository remains documentation-only until reviewed build configuration and patches are imported. Do not treat this as a complete recipe yet.

1. Select the pinned CEF and Chromium revisions in BUILD_MANIFEST.json. Confirm actual upstream compatibility and depot_tools pin.
2. Install revision-compatible Windows SDK and Visual Studio tooling; record precise versions. Use the upstream CEF automation workflow in an isolated workspace. See [CEF automated builds](https://github.com/chromiumembedded/cef/wiki/AutomatedBuildSetup).
3. Record effective GN args, target architecture and local patches with checksums and provenance. Review locale/MIDL differences; do not disable verification or sandboxing.
4. Compile Release x64, preserving incremental output on failure. Validate exit code and artifacts (libcef.dll and selected sample applications).
5. Use the checked-out CEF make_distrib script and its documented options for the selected revision. Build minimal/client packages as applicable; do not advertise Debug or symbols unless actually built.
6. Validate extracted packages in clean Windows, integrate with Genesis, audit licenses and generate hashes. Follow RELEASE_CHECKLIST.md.

Avoid deleting or moving a live workspace. Exact commands, GN args and verified patches remain pending import.
