# addon-audiocpp

Home Assistant add-on that runs [audio.cpp](https://github.com/0xShug0/audio.cpp) as a
local audio inference server: text-to-speech, speech-to-text, VAD and more, on CPU or on
the host iGPU through Vulkan.

This is a **thin add-on**: audio.cpp is never built here. The image layers the official
upstream image (`ghcr.io/0xshug0/audio.cpp:0.9.8-full-vulkan`, audio.cpp v0.9.8, Apache-2.0)
plus the Vulkan userspace packages and an entrypoint that turns the add-on options into a
server configuration.

The add-on version follows the upstream release it wraps (`0.9.8` = upstream v0.9.8); add a
`.N` suffix only when the add-on carries local fixes on top of that upstream release.
Images are built and published by GitHub Actions on a GitHub Release to
`ghcr.io/grunjol/addon-audiocpp`.

## Install

1. **Settings → Add-ons → Add-on store → ⋮ → Repositories**.
2. Add `https://github.com/grunjol/hassio-repository`.
3. Install **audio.cpp** and start it. The selected models are downloaded on first start
   into `/share/audiocpp/models`.

Full option documentation lives in the add-on **Documentation** tab ([`DOCS.md`](DOCS.md)).

## Release

The source code and GitHub Actions build live in
[`grunjol/addon-audiocpp`](https://github.com/grunjol/addon-audiocpp). To publish a
release there, bump `audiocpp/config.yaml`, update `audiocpp/CHANGELOG.md`, and publish a
GitHub Release whose tag equals the version (for example `0.9.8`). That triggers the
workflow which builds `amd64` and `aarch64` and publishes
`ghcr.io/grunjol/addon-audiocpp:<version>` and `:latest` behind a multi-architecture
manifest.

Then sync this catalog directory (`config.yaml`, `CHANGELOG.md`, `DOCS.md`, `README.md`,
`translations/`, icons) and push `hassio-repository` so HA Supervisor can offer the
update.

## Layout

```text
config.yaml              # options, schema, devices, ingress
CHANGELOG.md / DOCS.md
README.md
icon.png / logo.png
translations/en.yaml
```

## Licenses

This add-on (this repository) is Apache-2.0. audio.cpp is Apache-2.0 (ShugoAI LLC).
Every GGUF model keeps its original license (`docs/model_licenses.md` in the audio.cpp
repository) and several families are not cleared for commercial use — check before using
it outside a private installation.
