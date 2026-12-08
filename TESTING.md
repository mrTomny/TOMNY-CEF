# Testing

## Evidence status
Local first-build progress has been reported; no test results or executable artifacts have been imported here. Windows acceptance and public release remain pending.

## Required tests
- Compile checks: exact pinned revision, effective GN flags, output verification; repeat incremental build.
- Runtime: cefclient/cefsimple as applicable, navigation, HTTPS, rendering, media as configured, clean exit and crash recovery.
- Integration: Genesis with compatible headers, wrapper and runtime resources; profiles, sandbox and subprocess lifecycle.
- Regression: memory/CPU, startup and page load with same environment and matching upstream baseline; repeat trials.

Test record: date, commit, environment, command, expected result, actual result, pass/fail/skip, log reference. Never count an unexecuted test as PASS. Do not use the active production workspace for destructive tests.
