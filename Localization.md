# Localization

[Wiki home](https://github.com/victron-venus/dbus-pump/wiki/Home)

[English](https://github.com/victron-venus/dbus-pump/blob/7d07e481f722b3cc984503f9388f8c9226e53cf1/README.md) · [Русский](https://github.com/victron-venus/dbus-pump/blob/7d07e481f722b3cc984503f9388f8c9226e53cf1/README.ru.md) ·
[Deutsch](https://github.com/victron-venus/dbus-pump/blob/7d07e481f722b3cc984503f9388f8c9226e53cf1/README.de.md) · [Nederlands](https://github.com/victron-venus/dbus-pump/blob/7d07e481f722b3cc984503f9388f8c9226e53cf1/README.nl.md)

Set `LANGUAGE = "en"`, `"ru"`, `"de"` or `"nl"` in `local_config.py`.
Locale variants normalize to their base language; unsupported languages use
English. Reload configuration during an appropriate restart window because
shutdown can attempt valve closure.

Runtime localization covers display names and human-readable `GetText` for
state, mode, status and connection values. Bus names, paths, HA entities,
instances, serials, MQTT topics, raw numbers and English logs stay stable.
Clients may have their own language or cached display labels.

Each root README includes real setup, unit-conversion, control, troubleshooting
and development guidance. Detailed wiki/operator prose and SVG labels are English;
translated READMEs provide localized alternative text for the diagrams. Historical
release evidence is not claimed to be translated.

[Full translation workflow and catalog](https://github.com/victron-venus/dbus-pump/blob/7d07e481f722b3cc984503f9388f8c9226e53cf1/docs/operator/localization.md).
