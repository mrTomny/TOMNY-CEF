# Тестирование / Testing

[Русский](#русский) · [English](#english)

## Русский

### Доказательства
Сообщалось о ходе первой локальной сборки; результаты тестов и исполняемые файлы ещё не импортированы. Приёмка Windows и публичный релиз ожидаются.

### Обязательные проверки
- Компиляция: закреплённая ревизия, фактические GN args, проверка выходных файлов и повторная инкрементальная сборка.
- Runtime: cefclient/cefsimple по применимости, навигация, HTTPS, рендеринг, медиа согласно конфигурации, корректный выход и восстановление после сбоя.
- Интеграция: Genesis, совместимые заголовки, обёртка, runtime-ресурсы, профили, sandbox и жизненный цикл дочерних процессов.
- Регрессии: ОЗУ/ЦП, запуск, загрузка страниц в одинаковой среде с соответствующей сборкой upstream; повторные замеры.

Запись: дата, коммит, среда, команда, ожидаемый и фактический результат, PASS/FAIL/SKIP, ссылка на журнал. Незапущенный тест не считать PASS; не использовать активное пространство для разрушительных тестов.

---

## English

### Evidence status
Local first-build progress has been reported; no test results or executable artifacts have been imported here. Windows acceptance and public release remain pending.

### Required tests
- Compile checks: exact pinned revision, effective GN flags, output verification; repeat incremental build.
- Runtime: cefclient/cefsimple as applicable, navigation, HTTPS, rendering, media as configured, clean exit and crash recovery.
- Integration: Genesis with compatible headers, wrapper and runtime resources; profiles, sandbox and subprocess lifecycle.
- Regression: memory/CPU, startup and page load with same environment and matching upstream baseline; repeat trials.

Test record: date, commit, environment, command, expected result, actual result, pass/fail/skip, log reference. Never count an unexecuted test as PASS. Do not use the active production workspace for destructive tests.
