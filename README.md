# TOMNY CEF

Custom Chromium Embedded Framework distributions and reproducible engine patches by TOMNY LABS.

[Русская версия](README_RU.md) · [Build](BUILD.md) · [Roadmap](ROADMAP.md)

**Status: pre-release / first local build in progress (2026-12-08).** No validated binary release is available yet. The initial goal is a Windows x64 Release baseline, not a claim of improved performance or a new rendering engine.

The companion [TOMNY CEF Builder](https://github.com/mrTomny/TOMNY-CEF-Builder) manages the build lifecycle. This repository will contain engine-specific configuration, reviewable patches, provenance, test evidence and release metadata. Upstream Chromium and CEF are not vendored here.

Initial baseline: Chromium 158.0.8127.108, CEF branch 8127. See [manifest](BUILD_MANIFEST.json) for pinned revisions and unresolved verification items.

Before distributing binaries: successful compilation, official CEF packaging, clean Windows validation, Genesis integration, license and redistribution review, checksums. See [release checklist](RELEASE_CHECKLIST.md).

Upstream: [CEF](https://github.com/chromiumembedded/cef), [Chromium](https://chromium.googlesource.com/chromium/src/). Independent project, not affiliated with upstream maintainers. Licensing review is pending; no new blanket license is asserted.
