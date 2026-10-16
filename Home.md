# dbus-pump wiki

**Version scope:** unit normalization, runtime localization and stricter command
validation documented here are unreleased development changes. Use this source
revision or a release explicitly containing them; older releases differ.

A Home Assistant bridge for the tank, pump and valve on Victron Venus OS.
It publishes native D-Bus services and Cerbo MQTT telemetry. Source units are
explicit: a centimetre measurement is converted using calibrated vertical-cylinder
geometry before it becomes a percentage.

![Water readings and command ownership](https://raw.githubusercontent.com/victron-venus/dbus-pump/9a37e5bc81b5fc39a10bb9203a925d44d1df8266/docs/assets/architecture.svg)

## Read in your language

[English](https://github.com/victron-venus/dbus-pump/blob/9a37e5bc81b5fc39a10bb9203a925d44d1df8266/README.md) · [Русский](https://github.com/victron-venus/dbus-pump/blob/9a37e5bc81b5fc39a10bb9203a925d44d1df8266/README.ru.md) ·
[Deutsch](https://github.com/victron-venus/dbus-pump/blob/9a37e5bc81b5fc39a10bb9203a925d44d1df8266/README.de.md) · [Nederlands](https://github.com/victron-venus/dbus-pump/blob/9a37e5bc81b5fc39a10bb9203a925d44d1df8266/README.nl.md)

The READMEs cover setup and operation in all four languages. Detailed wiki and
operator pages currently use English. Runtime display labels also support
English, Russian, German and Dutch without changing protocol identities.

## Operator pages

1. [Installation](https://github.com/victron-venus/dbus-pump/wiki/Installation): dependencies, paths, updates and recovery.
2. [Configuration](https://github.com/victron-venus/dbus-pump/wiki/Configuration): primary source unit, entities and D-Bus.
3. [Calibration](https://github.com/victron-venus/dbus-pump/wiki/Calibration): cm → liters → %, worked example and limitations.
4. [Control and safety](https://github.com/victron-venus/dbus-pump/wiki/Control-and-safety): ownership, manual modes and stale data.
5. [Troubleshooting](https://github.com/victron-venus/dbus-pump/wiki/Troubleshooting): observe first, diagnose without toggling.
6. [Localization](https://github.com/victron-venus/dbus-pump/wiki/Localization): runtime language and translation contributions.
7. [Process and results](https://github.com/victron-venus/dbus-pump/wiki/Process-and-results): the conversion path and a dated Cerbo check.

The configured site runs HA automations for the water system and keeps bridge
`ENABLE_CONTROL=False`. That flag suppresses AUTO only; manual commands and
shutdown closure remain possible. The bridge does not arbitrate between writers.

[Project README](https://github.com/victron-venus/dbus-pump/blob/9a37e5bc81b5fc39a10bb9203a925d44d1df8266/README.md) · [Architecture](https://github.com/victron-venus/dbus-pump/blob/9a37e5bc81b5fc39a10bb9203a925d44d1df8266/docs/architecture.md) ·
[Contribution guide](https://github.com/victron-venus/dbus-pump/blob/9a37e5bc81b5fc39a10bb9203a925d44d1df8266/CONTRIBUTING.md) · [Release process](https://github.com/victron-venus/dbus-pump/blob/9a37e5bc81b5fc39a10bb9203a925d44d1df8266/RELEASING.md) ·
[Security](https://github.com/victron-venus/dbus-pump/blob/9a37e5bc81b5fc39a10bb9203a925d44d1df8266/SECURITY.md) · [Evidence](https://github.com/victron-venus/dbus-pump/blob/9a37e5bc81b5fc39a10bb9203a925d44d1df8266/docs/quality-evidence.md)

These pages are maintained in `docs/wiki` alongside the code. See
[wiki publishing instructions](https://github.com/victron-venus/dbus-pump/blob/9a37e5bc81b5fc39a10bb9203a925d44d1df8266/docs/wiki/README.md) for preparing a reviewed wiki checkout.
