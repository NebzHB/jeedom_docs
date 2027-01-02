---
layout: default
lang: en_US
title: Homebridge plugin - Matter changelog
description: Changelog of the Matter part of the Homebridge plugin
---

Matter changelog
================

In Beta
----------

**New: Matter**

- Your Jeedom devices can now also be controlled from **Google Home**, **Amazon Alexa**, **Samsung SmartThings** and any **Matter**-compatible app, in addition to HomeKit. Nothing to set up again: the devices, the generic types and the settings are the same. Everything is explained in the documentation (*Adding Jeedom to Matter* chapter).
- HomeKit does not change. In the Home app, keep the HomeKit bridge and do not add the Matter bridge as well: each device would be there twice.
- Matter requires IPv6 on your local network, and a compatible hub (HomePod, Apple TV, Google Nest, Echo, SmartThings hub…).

**Devices available in Matter:**

- **Lights**: on/off, dimmer, color temperature and color.
- **Outlets, switches and scenarios.**
- **Shutters**: position, stop and slat tilt. Shutters without a state have one button per action.
- **Locks**: lock and unlock.
- **Thermostats**: the setpoint, and the Heat, Cool and Off modes. HC thermostats also have their two setpoints and the Auto mode.
- **Fans**: on, off and speed.
- **Garages, gates and motorized windows**: open and close.
- **Taps, irrigation and valves**: open and close, with the duration.
- **Sensors**: temperature, humidity, brightness, door and window, motion, presence, smoke, CO, water leak, air quality, CO2, PM2.5, weather temperature and humidity.
- **Programmable switches and doorbells**: single, double and long presses, usable in automations. A remote control is a single accessory with all its buttons.
- **Push buttons and modes**: as outlets.
- **Speakers**: volume and mute.
- **Electric power, consumption and production**, on all devices. Production only exists in Matter.
- **Battery**: level and charging state, on each accessory of the device.
- Each app shows the types it knows: for example, Home does not show garages, valves or speakers in Matter yet. A table in the documentation gives the details.

**Plugin configuration page:**

- New **Matter** block next to HomeKit: QR code, manual pairing code, and the list of apps that added the bridge. Once the bridge is added, it reminds you how to add another app.
- The status banner checks what Matter needs: IPv6, network of the Docker container, reachable hubs, system time and bridge startup. It tells you what to do, with a command to copy when IPv6 was turned off during installation.
- New *Repair Matter* button in *Troubleshooting*: recreates the Matter bridge without touching HomeKit. *Repair* recreates both.
- New *View Matter internal logs* option, unticked by default to keep the log readable.
- Identifying an accessory from a Matter app shows its name on the configuration page, as with HomeKit.

**Good to know:**

- Homebridge is not Matter certified: the apps show a warning when you add the bridge; this is normal.
- **Google Home** also requires you to declare the bridge in a project under your name at Google, once: the steps are in the documentation.
- The plugin's QR code is for the first app. For the next ones, share the bridge from the first one.
- If you add a power, consumption or battery value to a device already in Matter, untick it and tick it again to make it appear (the log says so).

Development history
===========================

Details by date, for the record. The numbers are those of the PRs (**HJ**: homebridge-jeedom, **PL**: Jeedom plugin).

25-12-2026
----------

- Shutters: position, stop, tilt (HJ #377).
- Locks (HJ #379).
- Fans (HJ #380).
- Garages, gates and motorized windows (HJ #381).
- Taps, irrigation and valves (HJ #382).
- Carbon monoxide. Smoke detectors now also say why the alarm is sounding (HJ #383).
- Air quality, CO2 and PM2.5 (HJ #384).
- Programmable switches and doorbells (HJ #386).
- Push buttons and shutters without a state (HJ #387).
- Modes (HJ #388).
- Power, consumption and production on all devices, no longer only on outlets (HJ #389).
- HC thermostats (HJ #390).
- Thermostats with a single setpoint (HJ #394).
- Weather temperature and humidity (HJ #391).
- Speakers (HJ #392).
- Status banner: checks the Docker network and the hubs over IPv6, command to copy to enable IPv6 again (PL #400).
- Matter block: reminder, once the bridge is added, that the next apps are added from the first one (PL #403).

20-12-2026
----------

- Identifying an accessory no longer triggers two notifications when the identification stops earlier (HJ #375).

15-12-2026
----------

- DebugInfo: the Matter pairing codes are in a separate section, never copied for the forum (PL #338, #341).

14-12-2026
----------

- List of the apps that added the bridge, with their name (PL #331, #333).

13-12-2026
----------

- Configuration page: Matter block next to HomeKit, with the manual pairing code and the pairing state updated by itself (PL #297, #299, #301, #307).
- Status banner: checks IPv6, the system time and the start of the Matter bridge (PL #318).
- Troubleshooting buttons: the confirmation explains what happens to the Matter bridge (PL #309).
- Changing the bridge name asks for a confirmation if it is already paired in Matter (PL #318).

08-12-2026
----------

- Fixed errors at startup with long names containing accents (HJ #364).

29-11-2026
----------

- Compatibility with Homebridge 2.5.1: the "toggle" command (Google, Alexa, SmartThings…) now reaches Jeedom, and so does a held dimmer (HJ #360).
- A measurement added after an accessory was created no longer fills the log with errors: a single message explains how to get it (HJ #361).

03-11-2026
----------

- After a daemon restart, the accessories take the current state from Jeedom instead of the one from the previous start (HJ #344).

01-11-2026
----------

- Switch to Homebridge 2.5.0, required for colors and thermostats (PL #272, HJ #343).

30-10-2026
----------

- Lights: on/off, dimmer, color temperature and color (HJ #329, #330, #331).
- Lights: the right color is shown when a bulb reports both its color and its color temperature (HJ #332, #333).
- Outlets: toggling no longer sends two commands (HJ #328).
- Identifying an accessory writes its name in the log and shows it on the configuration page (HJ #337, #338, PL #267).
- Option to show or hide the internal Matter logs (PL #265).

22-10-2026
----------

- Pairing code shown when hovering over the Matter QR code (PL #249).

21-10-2026
----------

- Battery: level, low-level alert and charging state (HJ #309).
- Electricity production (HJ #316).
- Multi-outlets: power and consumption attached to the right outlet (PL #247).
- A device that is removed, disabled or unticked also disappears from Matter (HJ #312, #314).
- Brightness: very low or very high values are accepted (HJ #310).

Early October 2026
----------

- 05-10: Matter QR code and *Repair Matter* button on the plugin's configuration page.
- 02-10: sensors for temperature, humidity, brightness, door and window, motion, presence, smoke and water leak.
- 01-10: scenarios.

30-09-2026
----------

- First version: outlets and switches (HJ #303).
