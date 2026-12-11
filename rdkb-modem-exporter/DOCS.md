# RDK-B Modem Exporter

## Setup

1. Install the add-on, open the **Configuration** tab and enter the modem's **admin password**
   (the one you use for the modem's own web page). Check the modem address (`http://10.0.0.1` is the
   default of these gateways) and the user name (`admin`).
2. Start the add-on. After the first poll (up to two minutes) open **Modem** in the sidebar.
3. Optional: *Show in sidebar* and *Start on boot* are on the Info tab.

The add-on talks to the modem over the normal Home Assistant add-on network, so the modem must be
reachable from Home Assistant at the address you gave. The exporter is gentle with the modem: one
login, a poll every two minutes by default, and it backs off when the modem is slow or unreachable.
Do not lower the poll interval below 60 seconds; the modem's web interface is single-threaded and
the add-on refuses it.

## Options

| Option | Default | Meaning |
|---|---|---|
| `modem_url` | `http://10.0.0.1` | Address of the modem's web interface (no path) |
| `modem_username` | `admin` | The modem's admin user |
| `modem_password` | (required) | The modem's admin password; never logged |
| `modem_tls_verify` | `false` | Verify the certificate of an `https://` modem (they are self-signed) |
| `poll_interval` | `120` | Seconds between polls (60 to 3600) |
| `extended_stats` | `true` | Also read a few more read-only pages, at most one extra request per poll |
| `expose_wan_ip` | `true` | Show public addresses in the UI, MQTT and events; turn off before sharing screenshots or logs |
| `retention_days` | `30` | History kept, in the add-on's data directory |
| `mqtt_entities` | none | Extra entity groups: `registration`, `system`, `events` |
| `device_label` | from the modem | Home Assistant device title |
| `log_level` | `INFO` | `DEBUG`, `INFO`, `WARNING` or `ERROR` |
| `mqtt_host`, `mqtt_port`, `mqtt_username`, `mqtt_password` | empty | Only for a broker that is **not** the Mosquitto add-on |

Changes apply after the add-on is restarted.

## Home Assistant entities (MQTT)

When the **Mosquitto broker** add-on (or any broker the Supervisor knows about) is installed, the
add-on asks the Supervisor for the connection details: nothing to configure. A device with the
summary sensors, per-channel sensors and a *Modem Reachable* binary sensor appears under
**Settings > Devices & services > MQTT**. If you start the add-on before installing the broker,
restart the add-on afterwards. With no broker at all the add-on still works (UI and history), and
the log says `no MQTT broker found`.

For a broker elsewhere, fill in `mqtt_host` (and the user and password if it needs them). The
entity list and the automation blueprints are in the
[project documentation](https://github.com/mzac/rdkb-modem-exporter/blob/main/docs/home-assistant.md).

## The web interface

The UI is served through Home Assistant's ingress: Home Assistant does the login, and only the
Supervisor can reach it. It needs no port and works from the companion app too. The sidebar entry
is for administrators only (see the *Show in sidebar* switch and Home Assistant's user settings).

## Prometheus metrics

The add-on serves `/metrics` (and `/healthz`) on container port **8080**, which is **off by
default**. To scrape it, enter a host port next to `8080/tcp` on the **Network** tab and restart.
There is no login on that port; it answers nothing but metrics and health probes. Keep it on a
trusted network. Dashboards and alert rules are in the project's Grafana and Prometheus files.

## History and backups

The history database lives in the add-on's `/data` and is included in Home Assistant backups. The
add-on is stopped while a backup runs, so the database is consistent; polling resumes afterwards.

## Troubleshooting

* **The add-on stops at once with `config error`**: the log names the option. The password is
  required.
* **The page says the modem is not answering**: open the modem address from another device on the
  same network as Home Assistant. Only one session is allowed on these modems at a time: log out of
  the modem's own web page.
* **No MQTT entities**: check the log for `MQTT broker from the Supervisor`. Without it, install
  and start the Mosquitto broker add-on, then restart this add-on.
* **Blank page in the sidebar**: reload the Home Assistant page once after the first start.
* **Report a problem**: include the add-on log (the password is masked in it) in an issue at
  [mzac/rdkb-modem-exporter](https://github.com/mzac/rdkb-modem-exporter/issues). Never post a
  raw capture of the modem's pages.

## License

MIT. The add-on definition lives in [mzac/ha-addons](https://github.com/mzac/ha-addons); the
program in [mzac/rdkb-modem-exporter](https://github.com/mzac/rdkb-modem-exporter).
