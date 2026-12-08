# Контроль релиза / Release checklist

[Русский](#русский) · [English](#english)

## Русский

Все пункты открыты до появления доказательств. Приватный Preview не является публичным релизом.

- [ ] Версия/тег, коммит и рабочее дерево проверены.
- [ ] Записано происхождение upstream, инструментов и конфигурация.
- [ ] Нет секретов, личных путей и несогласованных ресурсов.
- [ ] Автотесты пройдены; ошибки и пропуски зафиксированы.
- [ ] Приёмка чистой Windows x64 пройдена; среда и журналы записаны.
- [ ] Release-компиляция завершена, runtime-артефакты присутствуют.
- [ ] Штатная упаковка CEF и smoke-тесты извлечённых примеров пройдены.
- [ ] Интеграция Genesis, настройки безопасности и сравнение с baseline проверены.
- [ ] Состав файлов и уведомления проверены; лицензия и распространение согласованы владельцем.
- [ ] SHA256SUMS и манифест созданы и независимо проверены.
- [ ] Примечания релиза отражают ограничения, нет неподтверждённых заявлений о скорости/безопасности.
- [ ] Владелец согласовал публикацию и изменение приватности.

Отметки одинаковых проверок в двух языковых разделах синхронизируются.

---

## English

All unchecked until evidence is attached. Private preview is not a public release.

- [ ] Exact version/tag and source commit recorded; working tree reviewed.
- [ ] Upstream/toolchain provenance and build configuration recorded.
- [ ] No secrets, personal paths or unapproved assets in source or package.
- [ ] Automated tests pass; failures/skips explicitly documented.
- [ ] Clean Windows x64 acceptance passes; logs and environment recorded.
- [ ] Release compilation succeeds; actual runtime artifacts present.
- [ ] Official CEF packaging and extracted sample smoke tests pass.
- [ ] Genesis integration validated; security defaults and baseline comparison reviewed.
- [ ] Exact shipped files and third-party notices reviewed; owner approves project license and redistribution.
- [ ] SHA256SUMS and manifest generated and independently checked.
- [ ] Release notes accurately describe limitations; no unsupported performance/security claims.
- [ ] Owner approves publishing and visibility change.

Synchronize completion of the same checks in both language sections.
