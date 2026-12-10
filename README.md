# scmmanager for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for scmmanager 3.12.4-alpine,
packaged unmodified from the official upstream Docker image.
Official site: https://scm-manager.org/
Help / documentation: https://github.com/scm-manager/scm-manager
Publisher: fe2131-art

## Package contents

The submitted package (`scmmanager-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `scmmanager-fe2131art.lang`, `scmmanager-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default SCM-Manager contacts plugin-center-api.scm-manager.org (plugin list with version, OS, architecture and JRE version), alerts.scm-manager.org, login-info.scm-manager.org and the scm-manager.org release feed; an admin can change or blank these URLs in the settings, and repository contents are not sent. Root-start exemption: the wrapper must start as root to generate the admin password in the TOS data folder and chown the data and cache folders to the scm user; it then drops privileges with setpriv and SCM-Manager runs as the unprivileged scm user (uid 1000, the image's own USER).

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default SCM-Manager contacts plugin-center-api.scm-manager.org (plugin list with version, OS, architecture and JRE version), alerts.scm-manager.org, login-info.scm-manager.org and the scm-manager.org release feed; an admin can change or blank these URLs in the settings, and repository contents are not sent.
