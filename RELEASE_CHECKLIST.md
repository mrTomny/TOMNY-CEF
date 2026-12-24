# Контроль релиза / Release checklist

[Русский](#русский) · [English](#english)

## Русский

Приватный Preview не является публичным релизом. На 24.12.2026 локально подтверждены компиляция, упаковка и проверка манифеста Package 15, два холодных запуска и конкретная регрессия Genesis. Эти результаты не заменяют полную релизную приёмку, экспорт соответствующих исходников и проверку лицензий.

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

Private preview is not a public release. December 24 local evidence confirms Package 15 compilation, packaging, manifest verification, two cold starts and the specific Genesis regression. These results do not establish full release acceptance, corresponding-source export or licensing clearance.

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
