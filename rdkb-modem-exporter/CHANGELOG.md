# Changelog

This add-on's version is the version of the `rdkb-modem-exporter` image it runs. The full release
notes are in the
[project changelog](https://github.com/mzac/rdkb-modem-exporter/blob/main/CHANGELOG.md).

## 2.2.1

* EMQX and other brokers the Supervisor does not know: new options `mqtt_tls`, `mqtt_tls_insecure`
  and `mqtt_discovery_prefix`; the log explains what to set when the Supervisor has no MQTT
  service; documentation "Using EMQX (or another broker)".
* Clearer option labels: `device_name` is the technical *Device id*, `device_label` the cosmetic
  *Display name*. The option keys are unchanged.

  Fixes in the exporter: a unique MQTT client id per instance (two copies with the same device id no
  longer kick each other off the broker) and the first values of a new device are sent again after
  discovery.

## 2.2.0

* First release of the add-on: options, MQTT through the Supervisor, ingress web UI, history in
  `/data`, optional Prometheus port.
