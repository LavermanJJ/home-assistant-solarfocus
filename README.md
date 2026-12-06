[![hacs_badge](https://img.shields.io/badge/HACS-Default-41BDF5.svg?style=for-the-badge)](https://github.com/hacs/integration)
[![Installs][installs-shield]][installs]
[![Version](https://img.shields.io/github/v/tag/lavermanjj/home-assistant-solarfocus?style=for-the-badge&label=Version&color=orange)](https://img.shields.io/github/v/tag/lavermanjj/home-assistant-solarfocus?style=for-the-badge&label=Version&color=orange)
[![License](https://img.shields.io/github/license/lavermanjj/home-assistant-solarfocus?style=for-the-badge)](https://img.shields.io/github/license/lavermanjj/home-assistant-solarfocus?style=for-the-badge)


<p align="center">
  <a href="https://github.com/lavermanjj/home-assistant-solarfocus">
    <img src="https://brands.home-assistant.io/solarfocus/logo.png" alt="Logo" height="80">
  </a>
</p>

<h3 align="center">Home Assistant Solarfocus eco<sup>manager-touch</sup> integration</h3>

<p align="center">
  Custom component for integrating <a href="https://www.solarfocus.com/">Solarfocus</a> heating systems into Home Assistant.
</p>


<details open="open">
  <summary>Table of Contents</summary>

1. [About](#about)
2. [Home Assistant Device Types](#home-assistant-device-types)
3. [Supported Solarfocus Software and Hardware](#supported-solarfocus-software-and-hardware)
4. [Getting Started](#getting-started)
   - [Prerequisites](#prerequisites)
   - [HACS Installation](#hacs-installation)
   - [Manual Installation](#manual-installation)
   - [Integration Setup](#integration-setup)
   - [Installation Parameters](#installation-parameters)
   - [Configuration Options](#configuration-options)
   - [Changing the Connection](#changing-the-connection)
   - [Removing the Integration](#removing-the-integration)
5. [Supported Functionality](#supported-functionality)
6. [How Data Is Updated](#how-data-is-updated)
7. [Use Cases](#use-cases)
8. [Known Limitations](#known-limitations)
9. [Troubleshooting](#troubleshooting)
10. [Contribution](#contribution)
11. [Localization](#localization)

</details>


## About

This Home Assistant custom component is a community driven effort to integrate Solarfocus heating systems to Home Assistant allowing to monitor and control heat pumps, biomass boilers, domestic hot water, buffers, solar, and more. It is not affiliated, associated, authorized, endorsed by, or in any way officially connected with the [SOLARFOCUS GmbH](https://www.solarfocus.com/en/footer-bar/about-us).

> **Warning**
> Use with caution, in case of doubt check with Solarfocus or your installer if a feature / functionality (e.g. cooling) is supported by your installation to avoid damages to your heating system or the building.

The project uses the Python library [aiosolarfocus](https://github.com/LavermanJJ/aiosolarfocus) for retrieving values via Modbus TCP from the heating system. It is the async successor of [pysolarfocus](https://github.com/LavermanJJ/pysolarfocus), which the integration used up to version 6.

## Home Assistant Device Types

The integration provides `sensor`, `binary_sensor`, `number`, `button`, `select`, `switch`,
`water_heater` and `climate` entities. [Supported Functionality](#supported-functionality)
lists which of them each component gets; the sections below describe the ones that need more
than a line.

### Climate

The climate entity supports running a heating circuit on its heating curve, heating or
cooling it with a flow temperature of your own, and switching it off. It sets the flow
temperature (_target temperature_) as well as the state (_preset_).

| Mode | Who decides the flow temperature |
|---|---|
| _Auto_ | The eco<sup>manager-touch</sup>, from the heating curve configured on the display. The thermostat shows no target temperature. |
| _Heat_ | Home Assistant: a fixed flow setpoint that replaces the heating curve. |
| _Cool_ | Home Assistant: a fixed cooling flow setpoint, see [Cooling](#cooling). |
| _Off_ | Nobody, the circuit is switched off. |

> **Important**
> _Heat_ and _Cool_ make Home Assistant the _external controller_ of the heating circuit. They
> write a fixed flow setpoint to register 32600, and the eco<sup>manager-touch</sup> uses that
> setpoint **instead of the heating curve** until something writes 0 again. The setpoint does
> not time out. Setting a target temperature switches a circuit on _Auto_ to _Heat_. This applies
> to every caller: dashboard cards, automations, scripts, and voice assistants or HomeKit
> bridges that expose the entity.
>
> **Turning the entity on selects _Auto_**, so switching the circuits on for the season leaves
> the heating curve in charge. To hand a circuit back to its heating curve, select _Auto_.
> Changing the _preset_ only writes the operating mode (32603), whatever the mode.

Section 6.2 of the Solarfocus Modbus specification requires all registers of a heating
circuit to be written together whenever the mode changes, otherwise the controller can end
up in an undefined state. Selecting a mode therefore writes:

| Mode | 32600 flow setpoint | 32602 cooling | 32603 operating mode | 32608 circuit mode |
|---|---|---|---|---|
| Auto | 0 (heating curve) | 0 | preset | 2 (heating + cooling) |
| Heat | setpoint | 0 | preset | 2 (heating + cooling) |
| Cool | setpoint | 1 | preset | 2 (heating + cooling) |
| Off | 0 | 0 | 3 (off) | 2 (heating + cooling) |

The specification writes 0 (continuous operation) into 32603 for heating and cooling. The
integration keeps the preset you configured instead and only switches a circuit that is off
back on, so a comfort, eco or auto schedule is not discarded when you switch modes.

Because _Auto_ and _Off_ write a flow setpoint of 0, the integration remembers the last
setpoint of _Heat_ and of _Cool_ and restores it when you select that mode again. If no
setpoint has been set yet, _Heat_ writes 30 °C and _Cool_ 19 °C. The remembered setpoints
survive a Home Assistant restart.

#### Cooling

> **Warning**
> Writing register 32602 **disables the dew point monitoring of the Solarfocus controller**.
> From then on the flow temperature has to be kept above the dew point of every room by
> Home Assistant. If it is not, condensate forms and can damage the building. A heat pump
> system that was not built for cooling can also be damaged. Check with Solarfocus or your
> installer whether cooling is supported by your installation before you use it.

Cooling is only offered from api version 22.090 on, as register 32608 does not exist below
it and the circuit cannot be switched to "heating + cooling" without it.

The integration does not calculate the dew point for you - it logs a warning the first time
a circuit is switched to cooling and otherwise leaves the responsibility with your
automations. The heating circuit exposes `room_temperature` and `humidity` sensors you can
build that on.

> **Warning**
> Feeding the external room humidity back to the heating system does **not** give you dew
> point protection. Per the specification, register 32607 "is only used for display in the
> visualization, the value is ignored for the dew point calculation". Active dew point
> monitoring means Home Assistant computing the dew point itself and driving the cooling
> flow setpoint (register 32600) accordingly, which is what the climate entity writes when
> you set its target temperature.

Note that the "outdoor shutdown temperature heating" parameter on the control panel stays
active for heating. If the outdoor temperature is above it, the circuit will not start
heating regardless of what is written over Modbus; set the parameter to 45°C to disable it.

![example](img/example.png)

### Photovoltaic

Next to the photovoltaic sensors read from the heating system, the integration provides `number` entities to feed the
heating system with values measured elsewhere in Home Assistant. This allows the eco<sup>manager-touch</sup> to optimize
the heating times and the consumption of self-produced electricity:

| Entity | Register | Description |
|---|---|---|
| `number.solarfocus_photovoltaic_smart_meter` | 33407 | Measured power at the house feed-in |
| `number.solarfocus_photovoltaic_photovoltaic` | 33408 | Generated power of the PV system |
| `number.solarfocus_photovoltaic_grid_im_export` | 33409 | Grid consumption (positive) / feed-in (negative) |
| `number.solarfocus_photovoltaic_hems_target_electrical_power` | 33415 | Target electrical power of the heat generator during PV overcharge (requires version `26.020`) |

Use an automation to forward the values of your own meters, e.g. on every state change of the corresponding sensor.

> **Important**
> The eco<sup>manager-touch</sup> rejects these values unless it is configured to accept them. In the _Photovoltaic_ mask
> of the display, set the source to `Modbus` and enter the IP address of your Home Assistant instance. Without this, all
> writes to these registers are ignored. It may take a moment until the transmitted values are shown on the display.

### External room sensors

A heating circuit can be fed with a room temperature and a room humidity measured elsewhere in
Home Assistant, so that a circuit without a Solarfocus room sensor can still be controlled:

| Entity | Register | Range | Description |
|---|---|---|---|
| `number.solarfocus_heating_circuit_1_indoor_temperature_external` | 32606 | 0 - 45 °C | Room temperature from an external controller |
| `number.solarfocus_heating_circuit_1_indoor_humidity_external` | 32607 | 0 - 100 % | Room humidity from an external controller |

Writing `0` is not a measurement of zero - the heating system then ignores the register and falls
back to its own sensor. Note that the humidity is only used for the display in the visualization
of the eco<sup>manager-touch</sup>, see the warning about the dew point under [Climate](#climate).

## Supported Solarfocus Software and Hardware

### Software

> **Important**
> This integration has been tested with Solarfocus eco<sup>manager-touch</sup> version `25.030`.

Supported versions: `20.110`, `21.140`, `22.090`, `23.010`, `23.020`, `23.040`, `23.080`,
`25.020`, `25.030`, `25.100` and `26.020` - every version the register layout changed in.
Features added after `26.020` are not yet supported. If the version on your display is not
one of these, pick the highest one below it: `25.110` is configured as `25.100`.

The eco<sup>manager-touch</sup> Modbus TCP specification can be found [here](https://www.solarfocus.com/de/partnerportal/pdf/open/UGFydG5lcmJlcmVpY2gtREUvUmVnZWx1bmdfZWNvbWFuYWdlci10b3VjaC9BbmxlaXR1bmdlbi9lY29tYW5hZ2VyLXRvdWNoX01vZGJ1cy1UQ1AtUmVnaXN0ZXJkYXRlbl9BbmxlaXR1bmcucGRm/117920/0/Lng_YSxpM245S30zMTc4W2Y8cVRRXWlJVWRQJDsv?serialNumber=21010).

### Hardware

The eco<sup>manager-touch</sup> can integrate the following heating systems
- [Vamp<sup>air</sup>](https://www.solarfocus.com/en/products/air-source-heat-pump-vampair) heat pumps
- [Thermin<sup>nator</sup>](https://www.solarfocus.com/en/products/biomassheating) biomass boilers
- [Ecotop<sup>light</sup> / Ecotop<sup>zero</sup>](https://www.solarfocus.com/de/produkte/biomasseheizung/pelletkessel/ecotop) biomass boilers (_beta_)
- [Octo<sup>plus</sup>](https://www.solarfocus.com/en/products/biomassheating/pellet-boiler/octoplus) biomass boilers
- [pellet<sup>elegance</sup>](https://www.solarfocus.com/pelletelegance) biomass boilers

| Components | Supported |
|---|---|
| Heating Circuit 1 - 8 (_Heizkreis_)| :white_check_mark: |
| Buffer 1 - 4 (_Puffer_) | :white_check_mark: |
| Solar (_Solar_)| :white_check_mark: |
| Boiler 1 - 4 (_Boiler_) | :white_check_mark: |
| Heat Pump (_Wärmepumpe_) | :white_check_mark: |
| Biomass Boiler (_Kessel_) | :white_check_mark: | 
| Fresh Water Module 1 - 4 (_Frischwassermodul_) | :white_check_mark: |

## Getting Started

### Prerequisites

- Home Assistant v2026.9.0 or above.
- An eco<sup>manager-touch</sup> reachable over the network, with Modbus TCP enabled on its
  display. The integration reads and writes registers over Modbus TCP; there is no cloud
  account and no authentication involved.

### HACS Installation

You can find it in the default HACS repo. Just search `Solarfocus`.

[![hacs_badge](https://img.shields.io/badge/HACS-Default-41BDF5.svg?style=for-the-badge)](https://github.com/hacs/integration)


### Manual Installation

- Copy all files from `custom_components/solarfocus/` to `custom_components/solarfocus/` inside your config Home Assistant directory.
- Restart Home Assistant to install all dependencies

### Integration Setup

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=solarfocus) 

Setup runs in two steps: first the connection details, then the components your installation
has. The connection is tested before the second step is shown, so a wrong address is reported
right away.

### Installation Parameters

The first step of the setup asks for:

| Parameter | Default | Description |
|---|---|---|
| Name | `Solarfocus` | Name of the entry, shown wherever Home Assistant lists it. It can be changed at any time and two entries may share it: nothing of the entry is identified by it. |
| Host | `solarfocus` | Hostname or IP address of the eco<sup>manager-touch</sup>. |
| Port | `502` | Modbus TCP port of the controller. |
| Polling interval (s) | `10` | Seconds between two reads of the heating system. Values below 5 are rejected. If a read loses the connection, it is tried once more after 5 seconds before the entities go unavailable, so a network link that drops for a few seconds leaves no gap. |
| Solarfocus System | `Heat pump vampair` | `vampair`, `Therminator II`, `EcoTop`, `Pellet Elegance` or `Octoplus`. This decides which components the second step offers and which entities exist. It can be corrected afterwards, see [Changing the Connection](#changing-the-connection). |
| Solarfocus API Version | `23.020` | Software version of your eco<sup>manager-touch</sup>, see [Software](#software). Entities that need a newer version than the one selected are not created. |

The second step asks which components your installation has. Everything here can be changed
later, see below.

### Configuration Options

All of the following can be changed at any time via **Settings → Devices & Services →
Solarfocus → Configure**. Saving reloads the integration, so entities appear or disappear
immediately.

| Option | Range | Description |
|---|---|---|
| Polling interval (s) | ≥ 5 | Seconds between two reads. |
| Heating Circuit | 0 - 8 | Number of heating circuits (_Heizkreise_) to read. |
| Buffer | 0 - 4 | Number of buffer cylinders (_Puffer_). |
| Boiler | 0 - 4 | Number of boilers (_Boiler_). |
| Fresh water module | 0 - 4 | Number of fresh water modules (_Frischwassermodule_), from version `23.020`. |
| Circulation | 0 - 4 | Number of circulation groups (_Zirkulation_), one per boiler, from version `25.030`. |
| Differential control module | 0 - 4 | Number of differential control modules (_Differenzregelmodule_), two control loops each, from version `25.030`. |
| Solar | 0 - 4 | Number of solar circuits. More than one requires version `25.030`; below that only the first one is built, whatever the count says. |
| Heat Pump | on / off | vampair systems only. |
| Biomass boiler | on / off | Every system except the vampair. |
| Photovoltaic | on / off | Photovoltaic sensors and the `number` entities used to feed values back, see [Photovoltaic](#photovoltaic). |

Setting a count to 0 (or a switch to off) stops that component from being polled and removes
its entities.

### Changing the Connection

The address of the controller, its Modbus TCP port, which system it is and the API version are
what it takes to read the system at all, so they are not in the form above. Change them via
**Settings → Devices & Services → Solarfocus → the three-dot menu of the entry → Reconfigure**,
which asks for the connection on its own and leaves your component layout untouched.

| Setting | Description |
|---|---|
| Host | Address of the controller, e.g. after a DHCP change. |
| Port | Modbus TCP port. |
| Polling interval (s) | Seconds between two reads, the same setting as above. |
| Solarfocus System | Correct a system picked wrongly at setup, e.g. a pellet<sup>elegance</sup> added as an EcoTop before it was offered. Entities are identified by the name of the entry and their own key, neither of which holds the system, so every entity the two systems share keeps its history. Entities only the new system has appear empty until the next poll. See below for what happens to the ones only the old system had. |
| Solarfocus API Version | Raise this after a software update of the heating system to get the entities that version added. A version your display shows but the list does not offer is configured as the highest version below it, see [Software](#software). Setting it higher than the controller runs makes it answer the wrong registers, see [Troubleshooting](#troubleshooting). |

Changing between the vampair and any of the biomass boilers also switches the heat source the
entry reads, since no system has both. That removes the device of the old heat source and every
entity on it, history included — a vampair corrected to a Therminator loses its heat pump
entities. Changing between two biomass boilers leaves your component layout exactly as it is.

Either way, an entity the new system does not have simply stops being created. Its entry in the
entity registry stays behind and shows as unavailable, because nothing removes entities one at a
time — only whole devices. Delete those by hand if you want them gone.

### Removing the Integration

Go to **Settings → Devices & Services → Solarfocus**, open the three-dot menu of the entry
and choose **Delete**. This removes the config entry, its devices and all of their entities, and
stops the polling. Nothing is left behind on the heating system - the integration only reads
registers and writes the ones you changed from Home Assistant.

If the integration was installed manually rather than through HACS, also delete the
`custom_components/solarfocus/` directory from your Home Assistant configuration folder and
restart. Through HACS, remove it from the HACS integrations list instead.

Values that were written to the heating system (for example a target temperature, or the
photovoltaic registers) stay at the value last written. Set them back on the display of the
eco<sup>manager-touch</sup> if you do not want to keep them.

## Supported Functionality

The integration creates **one device per component**: every heating circuit, buffer, boiler,
fresh water module, solar circuit, circulation group and differential control module, plus the
heat pump, photovoltaic and biomass boiler, all of them attached to the
eco<sup>manager-touch</sup> as their hub. Multi-instance components are
numbered in the name of the device (`Heating circuit 2`), which is why the entities on them are
called `Supply temperature` rather than `Heating circuit 2 supply temperature`.

A device is what Home Assistant assigns an area to, so a heating circuit can sit in the room it
heats. **If your Solarfocus device was in an area, every component device starts out in that same
area**, so nothing drops out of a room-scoped automation or voice command on the upgrade; move
the ones that belong elsewhere and they stay where you put them.

Lowering a count or switching a component off removes its device and every entity on it, so
nothing is left behind holding the value it had when it was last polled.

**Your existing entity ids do not change.** Entities already in the registry keep the ids they
were given, so an installation upgrading from 5.1.0 keeps its `sensor.solarfocus_...` ids.

Entities added **after** the upgrade - a component whose count you raise, or a fresh installation -
are named the way Home Assistant composes an id from the device and the entity:
`sensor.heating_circuit_1_supply_temperature`. The device half follows the language of your
installation (`sensor.heizkreis_1_supply_temperature` on a German one); the half that names the
reading is always English.

| Platform | Component | Entities |
|---|---|---|
| `sensor` | eco<sup>manager-touch</sup> | Service code and installer code, see [Service menu codes](#service-menu-codes) |
| `sensor` | Heating circuit | Supply and room temperature, humidity, mixer valve, state |
| `sensor` | Buffer | Top and bottom temperature, state, mode, external sensors X35 / X36 / X44 |
| `sensor` | Boiler | Temperature, state, mode, single charge, circulation |
| `sensor` | Heat pump | Outdoor, supply and return temperature, flow rate, compressor speed, electrical and thermal energy and power, COP and overall performance, state |
| `sensor` | Biomass boiler | Temperature, return temperature, status, message number, cleaning, ash container, outdoor temperature, operating mode, log wood, pellet usage, heat energy |
| `sensor` | Solar | Collector, supply, return and buffer temperatures, flow, current power, yields, state |
| `sensor` | Photovoltaic | Power, house consumption, heat pump consumption, grid import and export |
| `sensor` | Fresh water module | State, supply and target temperature, flow rate |
| `sensor` | Circulation | Temperature |
| `sensor` | Differential control module | Both temperatures of each of the two control loops |
| `binary_sensor` | Heating circuit | Limit thermostat, circulator pump |
| `binary_sensor` | Buffer | Pump |
| `binary_sensor` | Heat pump | EVU lock active, defrost active, boiler charge |
| `binary_sensor` | Biomass boiler | Door contact |
| `binary_sensor` | Photovoltaic | Overcharge possible, overcharge active |
| `binary_sensor` | Fresh water module | Valve |
| `binary_sensor` | Circulation | Pump |
| `binary_sensor` | Differential control module | Relay of each control loop |
| `climate` | Heating circuit | One thermostat per circuit, see [Climate](#climate) |
| `water_heater` | Boiler | Domestic hot water |
| `number` | Heating circuit | Target supply and room temperature, external room temperature and humidity |
| `number` | Boiler | Target temperature |
| `number` | eco<sup>manager-touch</sup> | Installer code input, see [Service menu codes](#service-menu-codes) |
| `number` | Photovoltaic | Smart meter, photovoltaic, grid import/export, HEMS target power, see [Photovoltaic](#photovoltaic) |
| `select` | Heating circuit | Mode, heating mode, cooling |
| `select` | Boiler | Holding mode |
| `select` | Heat pump | Smart grid |
| `switch` | Heat pump | EVU lock |
| `button` | Boiler | Single charge, circulation |

Some noisier or less commonly used entities are created disabled; enable them on the device
page if you need them. Which entities exist also depends on the configured API version and on
the system - a Therminator has no heat pump sensors, and entities added in a later software
version only appear once that version is selected.

### Service menu codes

The eco<sup>manager-touch</sup> asks for a code before it lets anyone into its service menus, and
both codes are on the controller device rather than on a component. They read no register, which
is why they keep reporting once the integration is set up even when the heating system stops
answering - which is when they tend to be wanted - and they change at local midnight rather than
with the polling interval. (A Home Assistant restart while the heating system is unreachable is
the exception: the integration retries its setup until it can read the system once, and until
then none of its entities exist.)

| Entity | Platform | What it is |
|---|---|---|
| `Service code` | `sensor` | The code of the day: day of the month and month, each weighted with the day of the week. Nothing to enter. |
| `Installer code input` | `number` | The two-digit number the installer menu shows on the display. Type it in; it is kept across restarts. |
| `Installer code` | `sensor` | That number times the day of the week. Unknown until the number is entered. |

**The two installer entities are created disabled**, since entering the number is something an
installer does once - enable them on the device page of the eco<sup>manager-touch</sup> when you
need them. Enable **both**: `Installer code` has no source other than `Installer code input`, so
on its own it stays unknown. `Service code` is enabled.

### States of the mode and status entities

The state and mode entities report the value the heating system sends, as a number, and the
text you read in the interface is a translation of it. That is what Home Assistant expects of
an entity with a list of options, and it means the state does not change with the language.

So a condition or a template compares the number:

```yaml
condition:
  - condition: state
    entity_id: sensor.solarfocus_heat_pump_vampair_state
    state: "3" # Cooling
```

Picking the state in the automation editor does this for you - the dropdown shows the
translated texts and writes the matching number.

For the text itself, use `state_translated`, which follows the language of Home Assistant:

```yaml
{{ state_translated('sensor.solarfocus_heat_pump_vampair_state') }} # Cooling
```

The numbers are the ones in the Solarfocus register documentation, and the texts of every
state are listed in [`strings.json`](custom_components/solarfocus/strings.json).

## How Data Is Updated

The integration polls; the eco<sup>manager-touch</sup> does not push anything.

A single coordinator reads all configured components over one Modbus TCP connection, every
_polling interval_ seconds (10 by default). Every entity of the entry is updated from that one
read, so raising the number of components does not raise the number of round trips per
interval. The connection is opened once and re-established automatically if it drops.

If the heating system cannot be read at all, the entities of the entry become unavailable until
the next successful poll, and the failure is logged once rather than once per interval. The same
goes for a connection that drops part way through a poll: the components that were not reached
are not blamed for it, and the connection is re-established on the next interval. If a single
component cannot be read over a connection that is up while the others read fine, only the
entities of that component become unavailable and the rest carry on reading; the log names it and
a repair issue asks you to sort it out, since a register range a controller does not answer is
usually a component that is not installed or an API version set higher than the controller runs.

Writes go the other way and take effect immediately: setting a target temperature, pressing a
button or changing a select writes the register, re-reads the component it belongs to and
updates the entity right away, rather than waiting for the next interval.

## Use Cases

- **Feed your own meter readings back.** The heating system optimizes its running times around
  self-produced electricity if you push the values of your PV inverter and smart meter into it,
  see [Photovoltaic](#photovoltaic).
- **Room control without a Solarfocus room sensor.** Send the temperature of any Home Assistant
  sensor to a heating circuit, see [External room sensors](#external-room-sensors).
- **Cheap-tariff or surplus heating.** Use the `EVU lock` switch or the `Smart grid` select of
  the heat pump to block or request operation, driven by a dynamic electricity price or by PV
  surplus.
- **Hot water on demand.** Trigger the `Single charge` button of a boiler from an automation
  instead of keeping a schedule on the display.
- **Monitoring and statistics.** The heat pump energy sensors are `total_increasing`, so they
  can be added to the Energy dashboard, and the biomass boiler exposes pellet usage, ash
  container and cleaning levels for maintenance reminders.
- **Alerting.** `Message number` of the biomass boiler and the state sensors carry the
  translated fault texts of the controller and can be used for notifications.

## Known Limitations

These are properties of the integration or the Modbus interface, not bugs:

- **Polling only.** Changes made on the display of the heating system show up in Home Assistant
  after the next poll, not immediately.
- **No discovery.** The eco<sup>manager-touch</sup> announces itself over no protocol Home
  Assistant can pick up, so the address has to be entered by hand. Give the controller a fixed
  address or a DNS name.
- **No authentication.** Modbus TCP has none. Anyone with access to the network segment of the
  controller can read and write the same registers.
- **Register coverage follows the specification of the selected version.** Features the
  eco<sup>manager-touch</sup> only offers on its display, and registers added after `26.020`,
  are not available.
- **Entity ids added before and after 6.0.0 look different.** Entities in the registry keep the
  id they were given, so an upgraded installation has `sensor.solarfocus_...` ids while anything
  added afterwards is `sensor.heating_circuit_1_...`, composed by Home Assistant from the device
  and the entity. Nothing existing moves; the two styles simply coexist.
- **The device half of an entity id follows the language of the installation.** A German
  installation names new entities `sensor.heizkreis_1_supply_temperature`. The half that names
  the reading is always English.
- **An entry renamed twice before 6.0.0 can need one rename back.** Entities used to be
  identified by the name of the entry, so the upgrade has to work out which set of them you have
  been reading. It can, unless the entry was renamed more than once with at least the last rename
  made while the entry was not loaded - then no name the entry still knows is on any of its
  entities. The upgrade stops rather than guess, and the entry shows as failed to migrate. The
  warning in the log lists the unique ids of those entities; rename the entry to what they begin
  with and restart.
- **Writes can be ignored by the controller.** The photovoltaic registers only take effect once
  the display is configured for it, see [Photovoltaic](#photovoltaic), and the heating system
  keeps enforcing its own limits (for example the outdoor shutdown temperature) regardless of
  what is written.
- **Cooling turns off the dew point monitoring of the controller.** See the warning under
  [Cooling](#cooling).

## Troubleshooting

**Setup fails with "Failed to connect".**
Check that the address and port are right and reachable from the Home Assistant host
(`nc -z <host> 502`), and that Modbus TCP is enabled on the display of the
eco<sup>manager-touch</sup>. The controller accepts only a small number of connections at a
time, so close other Modbus clients pointing at it.

**All entities are unavailable.**
The heating system could not be read at all on the last poll. The log says why, once per outage
rather than once per interval. Common causes are the controller being restarted, a DHCP address
change (point the entry at the new address, see [Changing the Connection](#changing-the-connection))
or another Modbus client holding the connection.

**One component is unavailable while the rest updates.**
That component could not be read. The log names it, with a warning when it starts failing and
another when it recovers, and a repair issue is raised for it. If it fails on every poll, the
registers of that component are probably not answered by your software version - lower the API
version under [Changing the Connection](#changing-the-connection) or set the component to 0
under [Configuration Options](#configuration-options) if your installation does not have it.
Entities of a component that cannot be read do not accept writes either: a `switch`, `number`
or `select` on it is unavailable like everything else on it.

**Entities I expect are missing.**
Either the component is set to 0 in the options, or the entity needs a newer API version than
the one configured, or it does not exist for your system. Check the version selected under
[Changing the Connection](#changing-the-connection) against the version shown on your display -
if yours is not on the list, the highest version below it is the right choice - and note that
some entities are created disabled and have to be enabled on the device page.

**A device trigger or a device action in an automation stopped working.**
The entities moved from the one device an entry used to have onto the device of their component,
so an automation built in the UI against the old device no longer finds them. Open the automation
and pick the entity again - it will now be under `Heating circuit 1`, `Buffer 2` and so on. This
only affects automations that reference a **device**; anything naming an `entity_id` is unaffected.

**More than one solar circuit does not show up.**
Multiple solar circuits require API version `25.030` or newer. Below that the count is capped
at one.

**Values written from Home Assistant have no effect.**
For the photovoltaic registers, set the source to `Modbus` on the display, see
[Photovoltaic](#photovoltaic). For heating parameters, check that the heating system is not
overruling the value with a limit configured on the display.

**Getting a debug log.**
Add the following to `configuration.yaml` and restart, or use **Enable debug logging** on the
integration page:

```yaml
logger:
  default: info
  logs:
    custom_components.solarfocus: debug
    aiosolarfocus: debug
```

The debug log contains the registers being read and written, which is what an issue report
needs.

## Contribution

If you encounter issues or have any suggestions consider opening issues and contributing through PR. If you are ready to contribute to this please read the [Contribution guidelines](CONTRIBUTING.md).

## Localization

Currently the integration supports the following languages:

- English
- German



[installs-shield]: https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fanalytics.home-assistant.io%2Fcustom_integrations.json&query=%24.solarfocus.total&style=for-the-badge&label=Installs&color=green
[installs]: https://analytics.home-assistant.io/custom_integrations.json
