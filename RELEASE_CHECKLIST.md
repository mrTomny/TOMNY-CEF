# Контроль релиза / Release checklist

[Русский](#русский) · [English](#english)

## Русский

Приватный Preview не является публичным релизом. На 27.12.2026 готовится 0.2.0 (внутренний Package 32): подтверждены компиляция, упаковка, сверка 1254/1254 записей манифеста, два холодных запуска, MP4/WebM в Genesis и штатная загрузка изменённой FFmpeg DLL. Эти результаты не заменяют полную релизную приёмку, экспорт соответствующих исходников и проверку лицензий.

- [ ] Версия/тег, коммит и рабочее дерево проверены.
- [ ] Записано происхождение upstream, инструментов и конфигурация.
- [ ] Нет секретов, личных путей и несогласованных ресурсов.
- [ ] Автотесты пройдены; ошибки и пропуски зафиксированы.
- [ ] Приёмка чистой Windows x64 пройдена; среда и журналы записаны.
- [x] Release-компиляция завершена, runtime-артефакты присутствуют.
- [x] Штатная упаковка CEF и smoke-тесты извлечённых примеров пройдены.
- [ ] Интеграция Genesis, настройки безопасности и сравнение с baseline проверены.
- [ ] Состав файлов и уведомления проверены; лицензия и распространение согласованы владельцем.
- [x] Внутренний манифест Package 32 (1254 файла) независимо проверен.
- [ ] SHA256SUMS будущего релизного архива созданы и сверены.
- [ ] Примечания релиза отражают ограничения, нет неподтверждённых заявлений о скорости/безопасности.
- [ ] Владелец согласовал публикацию и изменение приватности.

Отметки одинаковых проверок в двух языковых разделах синхронизируются.

---

## English

Private preview is not a public release. December 27 local evidence for 0.2.0 (internal Package 32) confirms compilation, packaging, 1254/1254 manifest entries, two cold starts, MP4/WebM in Genesis and normal loading of a modified FFmpeg DLL. These results do not establish full release acceptance, corresponding-source export or licensing clearance.

- [ ] Exact version/tag and source commit recorded; working tree reviewed.
- [ ] Upstream/toolchain provenance and build configuration recorded.
- [ ] No secrets, personal paths or unapproved assets in source or package.
- [ ] Automated tests pass; failures/skips explicitly documented.
- [ ] Clean Windows x64 acceptance passes; logs and environment recorded.
- [x] Release compilation succeeds; actual runtime artifacts present.
- [x] Official CEF packaging and extracted sample smoke tests pass.
- [ ] Genesis integration validated; security defaults and baseline comparison reviewed.
- [ ] Exact shipped files and third-party notices reviewed; owner approves project license and redistribution.
- [x] Internal Package 32 manifest (1254 files) independently verified.
- [ ] SHA256SUMS for the final release archives generated and verified.
- [ ] Release notes accurately describe limitations; no unsupported performance/security claims.
- [ ] Owner approves publishing and visibility change.

Synchronize completion of the same checks in both language sections.
