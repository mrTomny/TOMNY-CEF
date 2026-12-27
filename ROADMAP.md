# Дорожная карта / Roadmap

[Русский](#русский) · [English](#english)

## Русский

Предварительные этапы, не обязательства.
- Foundation / 0.1.0: локальная закреплённая Windows x64 Release, штатная упаковка и интеграция Genesis.
- 0.2.0: внутренний Package 32 принят по сборке, упаковке, интеграции Genesis и воспроизведению MP4/WebM. 1254/1254 записи манифеста сверены. Техническая заменяемость FFmpeg подтверждена загрузкой изменённой DLL; оставлены итоговые испытания, соответствующие исходники, лицензии и проверка чистой Windows. Выпуск под тегом 0.2.0 только после приёмки.
- Воспроизводимость: проверенные патчи совместимости, GN args, происхождение инструментов и обезличенные журналы.
- Безопасность: отслеживать upstream-исправления; до публикации документировать обновления и регрессионные проверки.
- Исследования: изолированные оптимизации памяти, ЦП, сети, приватности, энергии; сравнивать с соответствующим upstream, не заявлять ускорение без измерений.
- Стабильный дистрибутив: повторяемость, права распространения, хеши, контроль релиза и политика поддержки.

---

## English

Provisional milestones, not commitments.

- Foundation / 0.1.0: local pinned Windows x64 Release, packaging and Genesis integration.
- 0.2.0: internal Package 32 accepted for build, packaging, Genesis integration and MP4/WebM playback. 1254/1254 manifest entries verified. Modified FFmpeg DLL loading validates technical replacement; final testing, corresponding source, licenses and clean Windows acceptance remain pending. Tag the release 0.2.0 only after acceptance.
- Reproducibility: archive reviewed compatibility patches, GN args, toolchain provenance and logs with personal data removed.
- Security maintenance: monitor upstream fixes; document update and regression process before public distribution.
- Research: isolated memory, CPU, network, privacy and energy improvements; measure against matching upstream builds. No performance claims without data.
- Stable distribution: repeatable builds, verified redistribution rights, checksums, release checklist, support policy.
