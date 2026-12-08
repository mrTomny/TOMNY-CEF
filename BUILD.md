# Building the engine

This repository is documentation-only until reviewed build configuration and patches are imported. Do not treat this as a complete recipe yet.

1. Select the pinned CEF and Chromium revisions in BUILD_MANIFEST.json. Confirm actual upstream compatibility and depot_tools pin.
2. Install revision-compatible Windows SDK and Visual Studio tooling; record precise versions. Use the upstream CEF automation workflow in an isolated workspace. See [CEF automated builds](https://github.com/chromiumembedded/cef/wiki/AutomatedBuildSetup).
3. Record effective GN args, target architecture and local patches with checksums and provenance. Review locale/MIDL differences; do not disable verification or sandboxing.
4. Compile Release x64, preserving incremental output on failure. Validate exit code and artifacts (libcef.dll and selected sample applications).
5. Use the checked-out CEF make_distrib script and its documented options for the selected revision. Build minimal/client packages as applicable; do not advertise Debug or symbols unless actually built.
6. Validate extracted packages in clean Windows, integrate with Genesis, audit licenses and generate hashes. Follow RELEASE_CHECKLIST.md.

Avoid deleting or moving a live workspace. Exact commands, GN args and verified patches remain pending import.
