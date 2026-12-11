# dvinyl for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for dvinyl 4.0.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/Kyonew/DVinyl
Help / documentation: https://github.com/Kyonew/DVinyl
Source repository: https://github.com/fe2131-art/tos-dvinyl
Publisher: fe2131-art

## Package contents

The submitted package (`dvinyl-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `dvinyl-fe2131art.lang`, `dvinyl-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-dvinyl#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-dvinyl (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: DVinyl sends no analytics or telemetry; metadata API keys (Discogs, TMDB and the like) are optional and not preset, and a source whose key is missing stays disabled. When you add an item it may query the metadata provider for that media type (for example Discogs, Open Library, TMDB, IGDB, ScreenScraper, Rebrickable or BoardGameGeek) with the search terms you enter, and the official image carries the upstream ScreenScraper developer pair for that source; optional OIDC sign-in, AI assist and push notifications only connect where you configure them. Your collection, accounts, images and generated secrets stay in the app data folder only. Root-start exemption: the entrypoint wrapper must generate the random PASSJWT, SESSION_SECRET and SETUP_TOKEN into the app data folder and hand that folder to uid 1000, then drops to the unprivileged upstream user node (1000) with su for the server itself

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: DVinyl sends no analytics or telemetry; metadata API keys (Discogs, TMDB and the like) are optional and not preset, and a source whose key is missing stays disabled. When you add an item it may query the metadata provider for that media type (for example Discogs, Open Library, TMDB, IGDB, ScreenScraper, Rebrickable or BoardGameGeek) with the search terms you enter, and the official image carries the upstream ScreenScraper developer pair for that source; optional OIDC sign-in, AI assist and push notifications only connect where you configure them. Your collection, accounts, images and generated secrets stay in the app data folder only.
