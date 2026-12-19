# its-mytabs for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for its-mytabs 1.8.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/louislam/its-mytabs
Help / documentation: https://github.com/louislam/its-mytabs
Source repository: https://github.com/fe2131-art/tos-its-mytabs
Publisher: fe2131-art

## Package contents

The submitted package (`its-mytabs-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `its-mytabs-fe2131art.lang`, `its-mytabs-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-its-mytabs#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT License licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-its-mytabs (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry and no automatic update check. On first start the server downloads two npm packages (hono and @hono/node-server) from registry.npmjs.org, because deno.jsonc ships with "lock": false and ~ version ranges that resolve to patch versions newer than the image cache; the packages are cached in the container afterwards. The server contacts huggingface.co (Demucs model) and registry.npmjs.org (ONNX Runtime) only when a signed-in user starts the optional audio separation or mute feature and chooses to download the model. The browser loads YouTube's player API and embeds only when the user plays a YouTube-synced tab. External links open only when clicked. This package is not affiliated with or endorsed by the It's MyTabs project.

## Licence

Upstream licence: MIT License
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry and no automatic update check. On first start the server downloads two npm packages (hono and @hono/node-server) from registry.npmjs.org, because deno.jsonc ships with "lock": false and ~ version ranges that resolve to patch versions newer than the image cache; the packages are cached in the container afterwards. The server contacts huggingface.co (Demucs model) and registry.npmjs.org (ONNX Runtime) only when a signed-in user starts the optional audio separation or mute feature and chooses to download the model. The browser loads YouTube's player API and embeds only when the user plays a YouTube-synced tab. External links open only when clicked. This package is not affiliated with or endorsed by the It's MyTabs project.
