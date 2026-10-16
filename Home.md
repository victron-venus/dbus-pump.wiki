# dbus-pump wiki

A Home Assistant bridge for the tank, pump and valve on Victron Venus OS.

**Version scope:** unit normalization, runtime localization and stricter command validation are unreleased development changes. Use the documented source revision or a release explicitly containing them; older releases differ.

![Water readings and command ownership](https://raw.githubusercontent.com/victron-venus/dbus-pump/2c5045fb298e4f3428cb34c4775960d43e2ffc52/docs/assets/architecture.svg)

## Read in your language

[English](https://github.com/victron-venus/dbus-pump/blob/2c5045fb298e4f3428cb34c4775960d43e2ffc52/README.md) · [Русский](https://github.com/victron-venus/dbus-pump/blob/2c5045fb298e4f3428cb34c4775960d43e2ffc52/README.ru.md) · [Deutsch](https://github.com/victron-venus/dbus-pump/blob/2c5045fb298e4f3428cb34c4775960d43e2ffc52/README.de.md) · [Nederlands](https://github.com/victron-venus/dbus-pump/blob/2c5045fb298e4f3428cb34c4775960d43e2ffc52/README.nl.md)

[Operator guide](https://github.com/victron-venus/dbus-pump/blob/2c5045fb298e4f3428cb34c4775960d43e2ffc52/docs/operator/README.md) covers installation, configuration, calibration, control ownership, localization and troubleshooting.

The configured site runs HA automations for the water system and keeps bridge `ENABLE_CONTROL=False`. That flag suppresses AUTO only; manual commands and shutdown closure remain possible.

[Canonical wiki sources](https://github.com/victron-venus/dbus-pump/tree/2c5045fb298e4f3428cb34c4775960d43e2ffc52/docs/wiki) are versioned alongside the code.
