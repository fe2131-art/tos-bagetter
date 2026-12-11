# bagetter for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for bagetter 1.6.6,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/bagetter/BaGetter
Help / documentation: https://github.com/bagetter/BaGetter
Source repository: https://github.com/fe2131-art/tos-bagetter
Publisher: fe2131-art

## Package contents

The submitted package (`bagetter-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `bagetter-fe2131art.lang`, `bagetter-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-bagetter#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-bagetter (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the upstream mirror to nuget.org is disabled and the server makes no outbound connections and sends no analytics or telemetry; it only serves NuGet packages you push to it. Packages, symbols, the SQLite database and the generated API key and read password stay in the app data folder only. Root-start exemption: the entrypoint wrapper must generate the random push API key and read password and hand the app data folder to uid 1654, then drops to the unprivileged upstream user app (1654) with su for the server itself

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the upstream mirror to nuget.org is disabled and the server makes no outbound connections and sends no analytics or telemetry; it only serves NuGet packages you push to it. Packages, symbols, the SQLite database and the generated API key and read password stay in the app data folder only.
