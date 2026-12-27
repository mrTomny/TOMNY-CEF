# Архитектура / Architecture

[Русский](#русский) · [English](#english)

## Русский

Основа — API CEF и рендеринг/runtime Chromium. TOMNY CEF — слой дистрибутивов и патчей, а не самостоятельный движок рендеринга.

```text
Закреплённые Chromium + CEF + depot_tools
  -> проверенные патчи для ревизии
  -> GN и инструменты Windows
  -> инкрементальная сборка Release x64
  -> штатная упаковка CEF
  -> smoke-тесты и интеграция Genesis
  -> манифест, уведомления, хеши, релиз
```

В 0.2.0 модуль FFmpeg отделён от libcef.dll как динамическая библиотека; её заменяемость проверена на изменённом исходнике с сохранением ABI. Полные исходные материалы и повторяемый рецепт ещё подлежат экспорту.

Builder отделён от runtime. История upstream и промежуточные результаты остаются локально; здесь — собственные изменения и их происхождение. Будущие оптимизации памяти, планирования процессов, сети и безопасности должны быть независимыми, обратимыми, проверенными на влияние на безопасность и сравнёнными с совместимой немодифицированной сборкой upstream. Не отключать sandbox и проверки безопасности ради сборки.

---

## English

Upstream CEF API and Chromium rendering/runtime remain the base. TOMNY CEF is the distribution and patch layer, not an independent rendering engine.

```text
Pinned Chromium + CEF + depot_tools
  -> reviewed, revision-specific patch set
  -> GN configuration + Windows toolchain
  -> incremental Release x64 build
  -> official CEF distribution tooling
  -> smoke tests + Genesis integration
  -> manifest, notices, checksums, release
```

In 0.2.0, FFmpeg is a DLL separate from libcef.dll; replacement with modified source and compatible ABI has been verified at load time. Full corresponding source and reproducible recipe remain to be exported.

Builder is a separate project. Its UI and scheduler do not belong in the runtime distribution. Keep upstream history and intermediate output in local workspaces, and store only authored changes and provenance here.

Future changes to memory, process scheduling, network or security must be independent, benchmarked against an unmodified compatible upstream baseline, reversible and reviewed for security impact. Never disable sandbox or security checks to make a build pass.
