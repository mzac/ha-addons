# RDK-B Modem Exporter

Live signal stats, history and Home Assistant entities for **RDK-B cable gateways** (Xfinity, Rogers,
Cox, Shaw, Videotron XB6 / XB7 / XB8), read from the modem's own web interface. It reads, it never
changes anything on the modem.

* A web UI in the Home Assistant sidebar: signal levels, channels, history charts, a diagnosis of
  what looks wrong and what to tell your ISP.
* Home Assistant entities through MQTT discovery (picked up automatically when the Mosquitto broker
  add-on is installed), plus ready-made automation blueprints.
* Prometheus metrics (optional port).

This add-on runs the same image as the standalone project:
[mzac/rdkb-modem-exporter](https://github.com/mzac/rdkb-modem-exporter). Setup and options: see the
**Documentation** tab.
