# Тестирование / Testing

[Русский](#русский) · [English](#english)

## Русский

### Доказательства
24.12.2026 — Package 15: локальная сборка и упаковка, 1250/1250 файлов манифеста; runtime smoke 2/2 холодных запуска, SDK Minimal собран. Локальные регрессии: простой поток navigation preload, поток TransformStream и baseline XHR — по 18 проверок. TransformStream первый запуск 16/18 из-за отдельной ошибки сокета 10055 до переключения, повтор 18/18. Проверены отсутствие пересечения двух маршрутов, F5 и возврат Direct. Автор подтвердил загрузку YouTube, 5/5 F5 и VPN + DNS. Воспроизведение медиа в отдельном smoke не проверялось, полный аудит изоляции и всех комбинаций не окончен. Сырые журналы и бинарники не импортированы. См. BUILD_MANIFEST.json.

27.12.2026 — Package 32: манифест независимо проверен 1254/1254, два холодных запуска PASS; отдельный runtime smoke воспроизведение не проверял. Автор подтвердил MP4 (H.264/AAC) и WebM (VP8/Vorbis) в Genesis. Изменён один исходник libavutil/error.c в изолированной копии, скомпилирован отдельно, DLL перелинкована на 351 входе. Неизменённый libcef.dll без предварительного импорта загрузил альтернативную DLL; контрольный код возвратил изменённую строку. Исходная DLL и исходник неизменны. Воспроизведение через альтернативную DLL, чистая Windows и полный аудит распространения — ещё не PASS.

### Обязательные проверки
- Компиляция: закреплённая ревизия, фактические GN args, проверка выходных файлов и повторная инкрементальная сборка.
- Runtime: cefclient/cefsimple по применимости, навигация, HTTPS, рендеринг, медиа согласно конфигурации, корректный выход и восстановление после сбоя.
- Интеграция: Genesis, совместимые заголовки, обёртка, runtime-ресурсы, профили, sandbox и жизненный цикл дочерних процессов.
- Регрессии: ОЗУ/ЦП, запуск, загрузка страниц в одинаковой среде с соответствующей сборкой upstream; повторные замеры.

Запись: дата, коммит, среда, команда, ожидаемый и фактический результат, PASS/FAIL/SKIP, ссылка на журнал. Незапущенный тест не считать PASS; не использовать активное пространство для разрушительных тестов.

---

## English

### Evidence status
December 24 — Package 15: local build/package, manifest 1250/1250 entries, runtime smoke 2/2 cold launches, minimal SDK packaged. Local regressions: plain navigation-preload stream, TransformStream and XHR baseline, 18 checks each. TransformStream initially 16/18 due to a separate socket error 10055 before route cutover; rerun 18/18. No route crossing, F5 and direct restoration verified in those scenarios. The author confirmed YouTube loading, 5/5 F5 and VPN + DNS. Media playback was not tested by the separate smoke run; broader isolation and combination acceptance remain pending. Raw logs and binaries are not imported. See BUILD_MANIFEST.json.

December 27 — Package 32: independently verified 1254/1254 manifest entries and two cold starts; media playback not exercised by the packaging smoke suite. The author verified MP4 (H.264/AAC) and WebM (VP8/Vorbis) in Genesis. One libavutil/error.c source file was modified in an isolated copy, compiled separately, and the DLL relinked with 351 inputs. Unchanged libcef.dll loaded the modified DLL without prior FFmpeg loading; the marker confirmed the modified implementation. Original source and DLL unchanged. Playback using the modified DLL, clean Windows and full redistribution audit remain open.

### Required tests
- Compile checks: exact pinned revision, effective GN flags, output verification; repeat incremental build.
- Runtime: cefclient/cefsimple as applicable, navigation, HTTPS, rendering, media as configured, clean exit and crash recovery.
- Integration: Genesis with compatible headers, wrapper and runtime resources; profiles, sandbox and subprocess lifecycle.
- Regression: memory/CPU, startup and page load with same environment and matching upstream baseline; repeat trials.

Test record: date, commit, environment, command, expected result, actual result, pass/fail/skip, log reference. Never count an unexecuted test as PASS. Do not use the active production workspace for destructive tests.
