# mzac Home Assistant apps

Install the RDK-B Modem Exporter app in one click (the repository is added if needed):

[![Open your Home Assistant instance and install the RDK-B Modem Exporter app (adds the repository if needed).](https://my.home-assistant.io/badges/supervisor_app.svg)](https://my.home-assistant.io/redirect/supervisor_app/?app=3f6e2cf8_rdkb-modem-exporter&repository_url=https%3A%2F%2Fgithub.com%2Fmzac%2Fha-apps)

Or only add the repository:

[![Open your Home Assistant instance and show the add app repository dialog with this repository pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fmzac%2Fha-apps)

Or add the repository by hand: **Settings > Apps > App store > (three dots) > Repositories**
and enter `https://github.com/mzac/ha-apps`.
Older Home Assistant versions call apps *add-ons* (**Settings > Add-ons > Add-on store**).

This repository used to be called `ha-addons`. If you added it under that address it keeps
working: GitHub redirects the old address and updates keep arriving. Home Assistant identifies
apps by the repository address, so switching to the new address makes them new apps. Back up an
installed app's data first, then reinstall it from `https://github.com/mzac/ha-apps`.

## Apps

| App | What it does |
|---|---|
| [RDK-B Modem Exporter](rdkb-modem-exporter/) | Signal stats, history, diagnosis and Home Assistant (MQTT) entities for RDK-B cable gateways (XB6 / XB7 / XB8). Runs the image of [mzac/rdkb-modem-exporter](https://github.com/mzac/rdkb-modem-exporter) (amd64, aarch64). |

## Maintenance

* `Lint` checks every add-on's `config.yaml` with the Home Assistant add-on linter.
* `Follow upstream release` runs daily: when `mzac/rdkb-modem-exporter` has a newer GitHub release
  whose image `ghcr.io/mzac/rdkb-modem-exporter:<version>` exists, it opens a pull request that
  sets the app `version` (= the image tag) and adds a changelog entry. It uses only this
  repository's own `GITHUB_TOKEN`; enable *Settings > Actions > General > Allow GitHub Actions to
  create and approve pull requests*. Pull requests opened with that token do not start other
  workflows: run `Lint` from the Actions tab on the branch before merging.
* Pre-release testing of a branch of the exporter on a real Home Assistant: see
  [.dev/local-addon](.dev/local-addon/README.md).

MIT license.
