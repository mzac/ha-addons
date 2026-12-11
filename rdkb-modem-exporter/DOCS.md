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
| `device_name` | empty (`helix_modem`) | **Device id** (MQTT topics + entity ids). Not a name. Leave empty; change only to run a second copy next to an existing one |
| `device_label` | from the modem | **Display name** (cosmetic): the device title in Home Assistant. Safe to change |
| `log_level` | `INFO` | `DEBUG`, `INFO`, `WARNING` or `ERROR` |
| `mqtt_host`, `mqtt_port`, `mqtt_username`, `mqtt_password` | empty | Only for a broker that is **not** the Mosquitto add-on (EMQX, an external broker) |
| `mqtt_tls`, `mqtt_tls_insecure` | empty (off) | TLS to that broker; `mqtt_tls_insecure` skips certificate verification (self-signed certificate) |
| `mqtt_discovery_prefix` | `homeassistant` | Only if Home Assistant's MQTT integration uses another discovery prefix |

Changes apply after the add-on is restarted.

## Home Assistant entities (MQTT)

When the **Mosquitto broker** add-on (or any broker the Supervisor knows about) is installed, the
add-on asks the Supervisor for the connection details: nothing to configure. A device with the
summary sensors, per-channel sensors and a *Modem Reachable* binary sensor appears under
**Settings > Devices & services > MQTT**. If you start the add-on before installing the broker,
restart the add-on afterwards. With no broker at all the add-on still works (UI and history), and
the log says `no MQTT broker found`.

For any other broker, fill in `mqtt_host` (see the next section). An explicit `mqtt_host` always
wins: the Supervisor is not asked at all. The entity list and the automation blueprints are in the
[project documentation](https://github.com/mzac/rdkb-modem-exporter/blob/main/docs/home-assistant.md).

## Using EMQX (or another broker)

Only the **Mosquitto broker** add-on registers itself with the Supervisor. The EMQX add-on does
not declare an MQTT service, so on an EMQX system the log says
`no MQTT service from the Supervisor (HTTP 400 ...)`: that is expected. Set the options yourself:

1. **`mqtt_host`**: the broker's host name. For the community EMQX add-on this is
   **`a0d7b954-emqx`** (its own documentation gives `homeassistant` or `a0d7b954-emqx` for local
   clients; add-ons reach each other by the add-on id with `_` replaced by `-`, and
   `a0d7b954` is the id of the community add-ons repository). The id varies with the repository the
   EMQX add-on came from: on its Info page the add-on id is shown in the URL
   (`.../hassio/addon/<id>/info`), or check `GET /addons` in the Supervisor API. A broker on
   another machine (Docker, Kubernetes, a server): its host name or IP address.
2. **`mqtt_port`**: `1883` (plain, the default) or `8883` (TLS). With `8883` also turn on
   `mqtt_tls`; EMQX's default certificate is self-signed, so either turn on `mqtt_tls_insecure` or
   give the broker a certificate your system trusts.
3. **`mqtt_username` / `mqtt_password`**: a user that EMQX accepts. In the EMQX dashboard (in the
   Home Assistant sidebar, or port 18083; first login `admin` / `public`, change it) open
   **Access Control > Authentication**, create a *Password-Based* authenticator with the
   *Built-in Database* backend if there is none, then add a user to it (check the EMQX
   documentation for the current screens). Use the same user in Home Assistant's own MQTT
   integration. A broker with no authenticator accepts clients without a user name; leave the
   user and password empty then.
4. **`mqtt_discovery_prefix`**: leave empty unless you changed it in Home Assistant's MQTT
   integration.
5. Restart the add-on. The log shows the connection; a device **Cable Modem** (or the name from
   the modem) appears under **Settings > Devices & services > MQTT**.

Home Assistant itself must be connected to the same EMQX (MQTT integration) to turn the discovery
messages into entities.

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
* **No MQTT entities**: check the log for `MQTT broker from the Supervisor`. Without it, either
  install and start the Mosquitto broker add-on and restart this add-on, or set `mqtt_host` and the
  other MQTT options (EMQX: see above). A refused login shows up as `MQTT connection refused` with the
  reason code.
* **Blank page in the sidebar**: reload the Home Assistant page once after the first start.
* **Report a problem**: include the add-on log (the password is masked in it) in an issue at
  [mzac/rdkb-modem-exporter](https://github.com/mzac/rdkb-modem-exporter/issues). Never post a
  raw capture of the modem's pages.

## License

MIT. The add-on definition lives in [mzac/ha-addons](https://github.com/mzac/ha-addons); the
program in [mzac/rdkb-modem-exporter](https://github.com/mzac/rdkb-modem-exporter).
