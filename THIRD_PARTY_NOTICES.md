# Сторонние компоненты / Third-party notices

[Русский](#русский) · [English](#english)

## Русский

Перечень для будущей проверки, не полный комплект лицензионных уведомлений.

- CEF: https://github.com/chromiumembedded/cef — сохранять исходную лицензию и уведомления.
- Chromium: https://chromium.googlesource.com/chromium/src/ — компоненты имеют отдельные лицензии; собирать уведомления для фактически распространяемых артефактов.
- depot_tools: https://chromium.googlesource.com/chromium/tools/depot_tools/ — проверить условия при распространении инструментов.
- Visual Studio / Windows SDK / runtime Microsoft: проверить правила распространения; возможность установки не означает право распространять.
- FFmpeg: точный Chromium fork 42a2a7a2b2ceb0b1554af1e99a8cdaae189404bb, LGPL 2.1+ согласно конфигурации с CONFIG_GPL/NONFREE/VERSION3=0; отдельная DLL в Package 32. [Текст LGPL](licenses/FFmpeg-LGPL-2.1.txt), [LICENSE.md](licenses/FFmpeg-LICENSE.md). Полный исходный пакет и права кодеков ещё проверяются.
- [CEF LICENSE](licenses/CEF-LICENSE.txt) и [Chromium LICENSE](licenses/Chromium-LICENSE.txt) — тексты из локальной закреплённой ревизии; не являются полным списком уведомлений.
- Кодеки, графические библиотеки и runtime: проверить лицензионные и патентные последствия флагов и состава пакета.

Для каждой зависимости записать название, версию, источник, лицензию, обязательные уведомления, артефакты и решение проверки. Сохранять оригинальные уведомления. Бинарные файлы этим документом не одобрены.

---

## English

This is a tracking document, not a complete redistribution notice.

- CEF: https://github.com/chromiumembedded/cef — upstream license and notices must be retained as required.
- Chromium: https://chromium.googlesource.com/chromium/src/ — many components have independent licenses; collect notices from the exact shipped artifacts.
- depot_tools: https://chromium.googlesource.com/chromium/tools/depot_tools/ — verify terms if redistributing any tooling.
- Microsoft Visual Studio / Windows SDK / runtime components: review applicable redistribution terms; installation availability is not redistribution permission.
- FFmpeg: exact Chromium fork 42a2a7a2b2ceb0b1554af1e99a8cdaae189404bb, LGPL 2.1+ for the recorded CONFIG_GPL/NONFREE/VERSION3=0 configuration; separate DLL in Package 32. [LGPL text](licenses/FFmpeg-LGPL-2.1.txt), [LICENSE.md](licenses/FFmpeg-LICENSE.md). Full corresponding source and codec rights remain under review.
- [CEF LICENSE](licenses/CEF-LICENSE.txt) and [Chromium LICENSE](licenses/Chromium-LICENSE.txt): texts from the pinned local revision, not a complete notices bundle.
- Media codecs, graphics libraries and other bundled runtime components: review license and patent implications of actual build flags and distribution.

For every shipped dependency record name, exact version, source, license, applicable notice text, artifacts and review decision. Preserve original upstream notices. No binaries are approved by this document.
