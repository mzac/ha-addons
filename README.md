# mzac Home Assistant apps

Install an app in one click (the repository is added if needed):

* **RDK-B Modem Exporter** [![Open your Home Assistant instance and install the RDK-B Modem Exporter app (adds the repository if needed).](https://my.home-assistant.io/badges/supervisor_app.svg)](https://my.home-assistant.io/redirect/supervisor_app/?app=3f6e2cf8_rdkb-modem-exporter&repository_url=https%3A%2F%2Fgithub.com%2Fmzac%2Fha-apps)
* **OTADeck** [![Open your Home Assistant instance and install the OTADeck app (adds the repository if needed).](https://my.home-assistant.io/badges/supervisor_app.svg)](https://my.home-assistant.io/redirect/supervisor_app/?app=3f6e2cf8_otadeck&repository_url=https%3A%2F%2Fgithub.com%2Fmzac%2Fha-apps)
* **ttywall** [![Open your Home Assistant instance and install the ttywall app (adds the repository if needed).](https://my.home-assistant.io/badges/supervisor_app.svg)](https://my.home-assistant.io/redirect/supervisor_app/?app=3f6e2cf8_ttywall&repository_url=https%3A%2F%2Fgithub.com%2Fmzac%2Fha-apps)

Or only add the repository:

[![Open your Home Assistant instance and show the add app repository dialog with this repository pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fmzac%2Fha-apps)

Or add the repository by hand: **Settings > Apps > App store > (three dots) > Repositories**
and enter `https://github.com/mzac/ha-apps`.
Added the repository before 2026-12-13 as `https://github.com/mzac/ha-addons`? Keep it: GitHub redirects the old name. Do not add the new URL as well, or the app shows up twice (and a reinstall from the new one starts with empty history).
Older Home Assistant versions call apps *add-ons* (**Settings > Add-ons > Add-on store**).

## Apps

| App | What it does |
|---|---|
| [RDK-B Modem Exporter](rdkb-modem-exporter/) | Signal stats, history, diagnosis and Home Assistant (MQTT) entities for RDK-B cable gateways (XB6 / XB7 / XB8). Runs the image of [mzac/rdkb-modem-exporter](https://github.com/mzac/rdkb-modem-exporter) (amd64, aarch64). |
| [OTADeck](otadeck/) | Watch live TV from your HDHomeRun in any browser from the Home Assistant sidebar: as many channels at once as you have tuners, guide, captions, one tuner per channel. Runs the image of [mzac/otadeck](https://github.com/mzac/otadeck) (amd64, aarch64). |
| [ttywall](ttywall/) | A status wall for your home lab or NOC: Home Assistant, Kubernetes, Icinga, UniFi and more on the console of a Raspberry Pi or any Linux box, with a quiet flashing border when something needs attention, plus optional pictures (ADS-B radar, cameras, a studio clock). Configured in the sidebar. Runs the image of [mzac/ttywall](https://github.com/mzac/ttywall) (amd64, aarch64). |

## Maintenance

* `Lint` checks every app's `config.yaml` with the Home Assistant app linter.
* `Follow upstream release` runs daily for each app: when its upstream project
  (`mzac/rdkb-modem-exporter`, `mzac/otadeck`, `mzac/ttywall`) has a newer GitHub release whose image
  `ghcr.io/mzac/<project>:<version>` exists, it opens a pull request that
  sets the app `version` (= the image tag) and adds a changelog entry. It uses only this
  repository's own `GITHUB_TOKEN`; enable *Settings > Actions > General > Allow GitHub Actions to
  create and approve pull requests*. Pull requests opened with that token do not start other
  workflows: run `Lint` from the Actions tab on the branch before merging.
* Pre-release testing of a branch of the exporter on a real Home Assistant: see
  [.dev/local-addon](.dev/local-addon/README.md).

MIT license.
