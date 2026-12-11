# mzac Home Assistant add-ons

[![Open your Home Assistant instance and show the add add-on repository dialog with this repository pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fmzac%2Fha-addons)

Or add the repository by hand: **Settings > Add-ons > Add-on store > (three dots) > Repositories**
and enter `https://github.com/mzac/ha-addons`.

## Add-ons

| Add-on | What it does |
|---|---|
| [RDK-B Modem Exporter](rdkb-modem-exporter/) | Signal stats, history, diagnosis and Home Assistant (MQTT) entities for RDK-B cable gateways (XB6 / XB7 / XB8). Runs the image of [mzac/rdkb-modem-exporter](https://github.com/mzac/rdkb-modem-exporter) (amd64, aarch64). |

## Maintenance

* `Lint` checks every add-on's `config.yaml` with the Home Assistant add-on linter.
* `Follow upstream release` runs daily: when `mzac/rdkb-modem-exporter` has a newer GitHub release
  whose image `ghcr.io/mzac/rdkb-modem-exporter:<version>` exists, it opens a pull request that
  sets the add-on `version` (= the image tag) and adds a changelog entry. It uses only this
  repository's own `GITHUB_TOKEN`; enable *Settings > Actions > General > Allow GitHub Actions to
  create and approve pull requests*. Pull requests opened with that token do not start other
  workflows: run `Lint` from the Actions tab on the branch before merging.
* Pre-release testing of a branch of the exporter on a real Home Assistant: see
  [.dev/local-addon](.dev/local-addon/README.md).

MIT license.
