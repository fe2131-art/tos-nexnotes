# nexnotes for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for nexnotes 1.10.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/DerKezorm/nexnotes
Help / documentation: https://github.com/DerKezorm/nexnotes
Source repository: https://github.com/fe2131-art/tos-nexnotes
Publisher: fe2131-art

## Package contents

The submitted package (`nexnotes-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `nexnotes-fe2131art.lang`, `nexnotes-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-nexnotes#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-nexnotes (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: nexnotes sends no telemetry or analytics. Its update check asks GitHub for the newest release at most once a day, sending nothing but the question itself (no names, notes, settings or version); the setup page asks about it and the operator can switch it off. Link previews are on as packaged: when a member pastes a page address into a note, the server fetches that page's title and picture, and the operator can switch that off so nothing is fetched. As packaged it otherwise contacts outside systems only for things you configure yourself: mail through a mail server you set up, sign-in through an OpenID Connect provider you add, photos from your own Immich (off until the operator opens it), another nex app you connect, and browser push through the push service of a browser that allowed notifications. The iOS push relay is switched off in this package, and MCP access is off until the operator opens it. Nothing is sent to the nexnotes project or this package's publisher. The web UI at http://<NAS>:19031/ is plain HTTP: on first start read the random setup code from data/SETUP_CODE.txt in the app data folder (mode 600, never printed to the log) with the TOS file manager, create the first account, the operator, with it, then delete that file; only someone who can read the file can claim the instance, further accounts are by invitation or a configured provider only, and members can make read-only guest links and API tokens until the operator switches those off. Live editing uses a WebSocket on the same port, so an HTTPS reverse proxy in front must pass WebSockets through. Keep the port on a trusted LAN only and never expose it to the internet.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: nexnotes sends no telemetry or analytics. Its update check asks GitHub for the newest release at most once a day, sending nothing but the question itself (no names, notes, settings or version); the setup page asks about it and the operator can switch it off. Link previews are on as packaged: when a member pastes a page address into a note, the server fetches that page's title and picture, and the operator can switch that off so nothing is fetched. As packaged it otherwise contacts outside systems only for things you configure yourself: mail through a mail server you set up, sign-in through an OpenID Connect provider you add, photos from your own Immich (off until the operator opens it), another nex app you connect, and browser push through the push service of a browser that allowed notifications. The iOS push relay is switched off in this package, and MCP access is off until the operator opens it. Nothing is sent to the nexnotes project or this package's publisher. The web UI at http://<NAS>:19031/ is plain HTTP: on first start read the random setup code from data/SETUP_CODE.txt in the app data folder (mode 600, never printed to the log) with the TOS file manager, create the first account, the operator, with it, then delete that file; only someone who can read the file can claim the instance, further accounts are by invitation or a configured provider only, and members can make read-only guest links and API tokens until the operator switches those off. Live editing uses a WebSocket on the same port, so an HTTPS reverse proxy in front must pass WebSockets through. Keep the port on a trusted LAN only and never expose it to the internet.
