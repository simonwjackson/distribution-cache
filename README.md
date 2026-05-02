# distribution-cache

ccache artifacts for the `simonwjackson/rocknix` `custom` branch builds.

This repository holds per-stage `ccache` tarballs published as release assets
under the `ccache` tag by the build workflows. Each successful per-stage build
saves its post-build ccache here so subsequent builds can warm-start.

The build workflows in `simonwjackson/rocknix` first try to fetch caches from
this repository, then fall back to `ROCKNIX/distribution-cache` when an entry
is not yet present here.
