# Architecture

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

Builder is a separate project. Its UI and scheduler do not belong in the runtime distribution. Keep upstream history and intermediate output in local workspaces, and store only authored changes and provenance here.

Future changes to memory, process scheduling, network or security must be independent, benchmarked against an unmodified compatible upstream baseline, reversible and reviewed for security impact. Never disable sandbox or security checks to make a build pass.
