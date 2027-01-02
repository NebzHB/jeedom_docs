---
layout: default
lang: en_US
title: Homebridge plugin - Changelog
description: Homebridge plugin changelog
---
If nothing is mentioned, it is probably a small update for spelling, translation, security, a Homebridge package, a library or Jeedom V4 compatibility

Changelog
=========

In Beta
----------

**New:**

- Rooms in list view: one line per room, with the number of devices and scenarios sent, the devices with errors or to check, and filters (to check, enabled, disabled).
- Rooms in card view: the number of devices and scenarios sent is written out, the badges show how many devices have errors or need checking, and disabled rooms are greyed out. The filters are available in both views.
- Graphs in Eve: they are now stable, the option is no longer in alpha.
- Graphs in Eve: a device with several sensors (motion and brightness, door and temperature, switch and power...) shows all its graphs, and no longer only the one of its first sensor.
- Graphs in Eve: doors and windows show how long they have been open and closed in total.
- Graphs in Eve: lights, switches and scenarios show how long they have been on or, if they are off, when they were last used.
- Graphs in Eve: simple thermostats show when they are running. Eve calls it “valve position”: 100% when running, 0% when stopped.

**Fixes:**

- Rooms in list view: the warnings and errors from the last startup are visible again.
- The number of devices and scenarios sent, per room, no longer counts those disabled in Jeedom.
- **Scenarios: those in a room disabled for Homebridge are no longer sent**, just like devices. They therefore disappear from Home, along with their automations. To keep them, enable their room before updating.
- The battery of an offline device keeps its last known level in Home, instead of showing 0%.
- Graphs in Eve: consumption is more accurate, and a missing, negative or very high value no longer gives a false measurement.
- Graphs in Eve: the last opening and the number of openings of a door or window no longer change when the sensor sends the same state again. A wrong date that was already saved is corrected if Jeedom knows the right one, but the number of openings is not.
- Graphs in Eve: the history can be read as soon as Homebridge starts. It sometimes took a 10-minute wait.
- Graphs in Eve: renaming a device no longer loses its history, and two devices with the same name each have their own. If several of your devices have the same name, their history was mixed up: it starts again from zero.
- The log is no longer filled with “Configured Name” warnings at startup for buttons, doorbells and modes.
- Homebridge uses about 100 MB less memory, and the graphs in Eve write to the disk much less often. The dependencies must be reinstalled after updating the plugin.

28-12-2026
----------

**New:**

- At each startup, a history keeps what has changed and can affect Homebridge: accessories added, removed or recreated in Home, generic types, settings, configuration and versions. It is in DebugInfo and in the *homebridge_historique* log.
- Homebridge update (2.6.0): the dependencies must be reinstalled after updating the plugin.

**Fixes:**

- A device that causes an error at startup no longer prevents the others from working. It is left aside and its error is shown in red in the window of its room. If it was already in Home, it stays there with "No Response" until the error is fixed: it keeps its room and its automations.
- Shutters with a binary state (open / closed): Home follows the position again when the shutter is moved from Jeedom.
- Programmable switches: double and long presses are no longer taken for single presses. A "Multi-Value" button that was never set up uses the default values (0 single, 1 double, 2 long).
- Doorbell: it no longer rings a second time when its state goes back to 0.
- Valves: the duration set in Home is now sent to Jeedom (*Action/Generic valve Duration*).
- Speakers: mute follows Jeedom's state, and muting no longer acts on the volume when there is a command for it.
- HC thermostats: when a scene sets both setpoints at the same time, Jeedom now receives both.
- Lights: when a scene sets the brightness and the color temperature at the same time, Jeedom now receives both. The same goes for the two tilts of a shutter.
- Lights: after a brightness change in Home, the changes made afterwards from Jeedom reach Home again. A single light with adaptive lighting was enough to block them for all lights.
- The "Name changed" warning no longer appears by mistake when a scenario has the same number as a renamed device.

**Languages:**

- The documentation and the changelog now exist in English, German, Spanish, Italian and Portuguese, and open in Jeedom's language.
- Plugin translations corrected in these five languages. In Italian, the configuration page and the room window work again.

23-12-2026
----------

- Jeedom Health page: a simple warning (number of accessories close to the limit, changes to be applied…) no longer sets the plugin to NOK. Only real problems do (daemon stopped, more than 149 accessories, dependencies failed…).
- After saving a room, the plugin no longer asks you to restart the daemon for a device without a nickname.
- The plugin no longer asks you to restart the daemon when only a command's value has changed (a sunrise time, for example).
- Plugin log in debug: the synchronization details are no longer repeated each time Homebridge reads a device again.

22-12-2026
----------

**Security:**

- **IMPORTANT**: authentication in the Config-UI-X interface is now always on (the option to disable it has been removed). If you had disabled it, the interface asks you to log in: admin / admin by default if you never created an account. **Change this password** (Config-UI-X > three-dot menu at the top right > User Accounts).
- The small Homebridge server that receives Jeedom's settings (log level) now only accepts requests from Jeedom, on the same machine (127.0.0.1) and with the plugin's API key. Before, any device on the network could change Homebridge's log level.
- The API key used by Homebridge no longer appears in the log when Jeedom cannot be reached, nor on the plugin's information page (keys of the hkControl devices).
- The name of a plugin to install is now checked before being passed to npm.

**Connection between Homebridge and Jeedom:**

- Homebridge now reaches Jeedom through 127.0.0.1 (same machine) instead of its network address: no more trouble if Jeedom's IP address changes. If you changed Jeedom's whitelisted IPs (Settings > System > Configuration > Security), check that 127.0.0.1 is still there (it is by default).
- If Homebridge cannot reach Jeedom through 127.0.0.1, the log explains why: 127.0.0.1 missing from the whitelisted IPs, or Jeedom's internal access using https (not supported: set it back to http).
- If the plugin's API key is regenerated in Jeedom, restart the daemon (a message says so in the log).

**Plugin configuration page:**

- Reorganized page: connection state at the top, pairing, options, tools, and the troubleshooting actions grouped in a foldable section.
- You can see whether the bridge has been added to the Home app, and the state at the top of the page refreshes by itself (no need to reload any more).
- The banner at the top shows all the problems detected, with a button to fix them when possible: too many accessories for HomeKit (149 at most), daemon restarting in a loop, changes not yet applied (the daemon has to be restarted), avahi stopped, recent errors in the logs… Tags sum up the state (response time, number of accessories with a gauge) and the versions of Homebridge, Config-UI-X, Node.js and homebridge-jeedom.
- These checks also appear in Jeedom's Health page (with a new "Internal Access to Jeedom" row) and in DebugInfo.
- Renamed device: before the daemon restarts, the banner warns that the accessory will be recreated in Home (to be put back in its room, automations to check), and offers to use the old name as a nickname to avoid this. The creation log mentions it too.
- Troubleshooting buttons (Repair, Reinstall…): the confirmation explains what will happen and what to do before and after. After a repair, keep the new bridge name ("… Repaired xx"): it prevents the iPhone from confusing the new bridge with the old one.
- Additional platforms and accessories: a single *Platforms and Accessories* button and a window with two tabs, with each configuration in its own block, checked as you type (no need to separate them with "&#124;" any more, and a "&#124;" in a password or an address is no longer a problem). Your current configurations are carried over automatically.
- Plugins for Homebridge: new window. You search for a plugin before installing it (version, description, npm and GitHub links, compatibility with your installation), installed plugins are shown as cards with *Update* and *Uninstall*, and available updates are checked on opening. When you uninstall a plugin, the configuration that used it can be deleted at the same time. Plugins that offer a form are configured directly in Config-UI-X (*Configure* button).
- DebugInfo: summary at the top, foldable and colored categories, filter by device and "Copy for the forum" button. Passwords, the PIN and the keys are no longer shown.

**Rooms and devices:**

- Redesigned room window: one card per device with its generic type families and the warnings from the last start, search and filter, and a single Save button, then *Restart the daemon* to see the new warnings.
- In this window, the generic type menu suggests the ones that match the command in the device's families, actions show the name of the state they are linked to, and the nickname is edited directly in the card header (the recreation warning only appears if you really change the name).
- A tip appears when an action and its state do not have types from the same family, or when, in a device with several switches, an On or Off action is not linked to any state (the warning at startup also says so clearly, instead of "Pas de type générique").
- Plugin page: a red (error) or orange (warning) badge on the rooms that have devices to check after the last daemon start. In a room's window, devices with an error are shown in red.
- Fix: when you opened a second room in the plugin, its configuration window no longer worked properly (JavaScript error).

**Accessories:**

- Electric power (Eve): a negative power (solar feed-in) or one above 65 kW is now displayed correctly. The sound level (dB) is no longer limited to 255.
- Identifying an accessory no longer triggers two notifications when the identification stops earlier.
- Thermostat: the Off and Auto modes suggested automatically in the room window are applied even without saving.
- Alarm and thermostat: a mode left on "None" (Home, Night, Cool…) is no longer reported as a warning; it is simply not offered in Home.
- Air quality (custom index): the thresholds are also used when the command is a text containing a number, and the warning at startup explains better what is missing.

**Installation:**

- If the Homebridge package has already been updated manually to a newer version, the dependency installation keeps it instead of failing.
- Jeedom in a Docker container without systemd (NAS in particular): the dependencies can be installed again, and the daemon starts, stops and shows its state correctly.

19-12-2026
----------

- Homebridge package updated to 2.0.30

04-12-2026
----------
- Homebridge update (2.5.1): stability fixes.
- Homebridge package update (2.0.28): NodeJS 26.14 (used only by Homebridge) and Homebridge interface (Config-UI-X 5.30.2). The package no longer deletes the list of Homebridge plugins if its file is damaged (power cut during an update, for example).

17-11-2026 (Dependencies only)
-------
- **Gates / garages with a toggle button**: no more pulse when the gate or garage is already in the requested state. For example, "Hey Siri, close all the gates" no longer opens a gate that is already closed.

15-11-2026
----------
- Config-ui-x updated through the homebridge apt package

13-11-2026
----------
- homebridge apt package updated (which updates the NodeJS used by Homebridge)
- removed the error message when updating nodejs

10-11-2026
----------
- **Thermostats**: new "Auto" line in the mode customization: resend the setpoint (as before, by default), hide Auto in Home, or run a command (for example an air conditioner's Auto mode, also used by Siri for "turn on the AC").
- **Thermostats**: new "Off" line in the mode customization (thermostat and HC thermostat) to choose the off command. It is suggested automatically from its name (Arrêt, Éteint, Stop, Off…, with or without accents or capitals). Nothing changes for thermostats already configured: if "Off" did nothing in Home, reopen the customization and save.
- **Thermostats**: a warning appears in the homebridge log when no off command is configured ("Off" in Home then does nothing).
- **Thermostats**: Home now shows whether the thermostat is heating or cooling even without an "Etat (HUMAIN)" command (deduced from the state and the mode).
- **HC thermostats**: Home now shows whether the thermostat is on and whether it is heating or cooling (the tile stayed on "Off").
- **HC thermostats**: fixed the Heat, Cool and Off modes, which did nothing.
- **HC thermostats**: turning on a mode from Home (e.g. Heating from Off) no longer switches to another mode (Cooling) a few seconds later.
- **Thermostats**: Home showed "Auto" when the thermostat's mode had the same name as the off command (e.g. "Éteint") or an accented name: the right mode is now shown.
- **Thermostats**: the tile no longer briefly goes through "Auto" when the mode changes (virtual thermostats).
- **Identify**: identifying an accessory from Home (or while adding it) shows a notification with its name on the plugin's configuration page.
- The plugin's configuration page is restricted to administrators.
- Homebridge update (2.5.0).
- Homebridge package update (2.0.24).
- NodeJS package updated to version 26 (used only by Homebridge).
- axios library update.

30-10-2026
----------
- **Lights**: automatic migration (once, during the update) to binary Info/Light State + Info/Light Luminosity: the old Info/Lumière Etat (Binaire) becomes Info/Light State and the old numeric Info/Lumière Etat becomes Info/Light Luminosity. Devices with both a binary and a numeric Info/Lumière Etat (which appeared as two lights) are migrated too. Multi-light devices are not migrated. Details are in the homebridge log.
- **CO**: new generic type "CO Alarm (Homebridge)" for binary detectors (0 = normal, 1 = CO detected). The core's "CO (ppm)" generic type is now read as a level in ppm (shown in Home), with an alarm from 50 ppm if the device has no CO alarm. Binary commands that had the CO type were switched automatically to the CO alarm type during the update.
- **Multi-outlets**: power, consumption and the "in use" indicator are now attached to each outlet (in the order of the commands), if there are as many of them as outlets.
- **Multi-lights**: brightness, color and color temperature (and their commands) are now attached to each light (in the order of the commands), if there are as many of them as lights.
- New generic type "**Air quality (PM2.5) (Homebridge)**", shown along with the air quality index. Without an index on the device, air quality is calculated from PM2.5 (European standard).
- **Lights**: fixed the color and color temperature shown when the device has several.
- **Lights**: fixed an invalid color temperature when the value is empty or 0.
- **Lights**: without a minimum/maximum on the color temperature action, HomeKit's default range is used.
- **Plugin configuration**: the choice stays visible when an interface is saved (even if there is only one left), an interface that is ticked but missing is reported and ignored, and the pre-selection is fixed (exact internal IP).
- **DebugInfo**: shows the interface(s) used by Homebridge.
- **Memory check**: now also works in a container (LXC, Docker), and no more "dmesg" error in the http.error log.
- Improved Eve graphs.
- Code refactoring and simplification.
- express library update.
- Homebridge package update (2.0.22).
- **Split devices** (multi-outlets, multi-lights, multi-relays…): name "Device - Command" (instead of "/", not allowed in HomeKit), and the nickname is taken into account.

> Split devices (multi-outlets, multi-lights, multi-relays) change name ("Device - Command" instead of "Device / Command"). They therefore go back to Home's default room: put them back in place and check the automations that use them.

22-10-2026
----------
- NodeJS updated to 24.22.1

28-09-2026
----------
- New Generic Type "DOORBELL_STATE" "Doorbell State (Homebridge)", which applies to a binary info command. When this info goes to 1 (it is up to you to set it back to 0 in Jeedom if needed), it triggers a doorbell event in HomeKit => to be set up in the Home app. You can make the HomePods in the house ring, and you receive a notification such as "Someone rang the doorbell" in the room where you put the device (which appears as "Not Supported" in Home, but this is normal). This solves the delay before sounds start since AirPlay 2 for the homePTalk plugin if you use it as a doorbell!
- Fix when the Energy generic type is set but not Consumption
- Fixed the tolerance on the Shutters/Inverted shutters and Motorized windows generic types, now 1%
- Fixed a forgotten currentValue for the "Motorized windows" generic type and a real-time state on Shutters
- Fixed the units on the Visibility generic type
- Fixed the disabling of HTTPS so that it only applies to the homebridge-jeedom plugin and not to the other plugins for Homebridge
- Fixed the unnecessary double assignment of services: the daemon starts faster

27-09-2026
----------
- Fixed the backup exclusion (about 80 MB saved on the backup size)

25-09-2026
----------
- Homebridge package update

16-09-2026
----------
- Fixed the videoProcessor if you had one configured

11-09-2026
--------
- **Requires Jeedom 4.6 and Debian 12**
- Switch to Homebridge 2.4.0 (fixed version) in APT mode
- Switch to Service mode (hb-service)
- Switch to Homebridge-Config-UI-X 5.28.0 (latest)
- Uses its own NodeJS and NPM, separate from Jeedom's: NodeJS 24
- The core's NodeJS is no longer reinstalled when you use "Reinstall" or "Repair & Reinstall"
- homebridge-camera-ffmpeg v4 is installed automatically if you have no camera; if you have cameras, a migration is offered (required for Homebridge 2).
- Removed an old homebridge-camera-ffmpeg migration that could still show up sometimes...
- Switch to the AVAHI advertiser instead of Bonjour-HAP.
- Better handling of scoped plugins @repo/homebridge-example (but they cannot be installed/uninstalled with "Manage plugins for Homebridge" yet, only with Config-ui-x)
- Checks that homebridge-jeedom is present before starting the daemon, so that the devices are not all reset to the default room if it is not.
- Updated the clipboard.js and QR code generation libraries.
- Removed the homebridge binaries and the plugins from the Jeedom backup (the configurations are kept)

> If you had additional plugins in homebridge, their configs are kept during the migration, **BUT** if they did not declare that they are compatible with Homebridge 2, you must reinstall them yourself (with Config-UI-X or "Manage plugins for homebridge"); they may go back to the default room or not work... If they declared that they are compatible with Homebridge 2, the plugin migrates them for you.

> ENABLING MATTER IN CONFIG-UI-X IS NOT RECOMMENDED YET!!! (you would only get the bridge on Matter, without any Jeedom accessories for now...)

21-08-2026
----------
> This is the last version compatible with Debian 11 (out of support from 30-08-2026) and Jeedom < 4.6
- Added the "Command type", "Command Min/Max" and "Example value" columns next to the generic type assignment, to better understand what value the info command provides and to find the right generic type more easily.
- Upgraded nodejs to 22 and homebridge to 1.11.2

31-10-2025
----------
- Homebridge update 1.11.1
- After a repair, the new name no longer contains a "_", which is discouraged in the latest iOS versions
- Cleaned up the logs to remove what relates to the config-ui-x interface in very verbose mode
- Various preparations for Homebridge v2

15-07-2025
----------
- Forced homebridge-config-ui-x to version 4.80.0, because version 5.0.0 seems to fail without a clear error message

07-04-2025 (dependencies only)
----------
- Fixed an ExpressJS 5 problem. (Breaking change, changing "query parser" to "extended")
- Fixed a crash when a color is not a string (wrong generic type applied)

24-03-2025
----------
- Removed the gpu_mem analysis in /boot/config.txt for RPi 4+
- Fix in preparation for Homebridge V2

26-02-2025
----------
- Removed the alert about jsonRPC being enabled or not in Jeedom, since this key no longer exists (no effect on the rest of the plugin)

21-02-2025
----------
- Homebridge 1.9.0
- Homebridge-camera-ffmpeg in v4 IF you accepted the window that opens in the homebridge configuration (and so did what is needed in the JSON and in Home) (change of installation source)
- Better translations

27-01-2025
----------
- Urgent new version. Homebridge-camera-ffmpeg released a version 4 last night that forces cameras into "unbridged" mode (this means cameras have to be added to Home manually, one by one).
- This version keeps version 3.1.4 of Homebridge-camera-ffmpeg until you accept the window that opens in the homebridge configuration (and so do what is needed in the JSON and in Home)

22-11-2024 - Dependencies only
----------
- Fixed the "Water leak" generic type so that it works like "Flood"

06-11-2024
----------
- Homebridge 1.8.5: no notable change

25-09-2024
----------
- Removed OMX, which is deprecated; only V4L remains (on RPi)
- Fixed a bug that prevented the list of installed plugins for homebridge from updating when an npm update is pending

24-09-2024
--------
- More information about the system when you use the "Community" icon
- If no suitable user is found for homebridge, one is created
- Translation update
- Added, in parentheses, the other plugins that may use the same generic types in the plugin (e.g. Jeemate, FreeboxOS…)
- ffmpeg-for-homebridge is installed separately from homebridge-camera-ffmpeg (otherwise, strangely, it does not install its special version of ffmpeg?!)
- ffmpeg-for-homebridge is now always used as the videoProcessor of homebridge-camera-ffmpeg

12-09-2024
-------------
- Migration to Node.js 20

10/11-09-2024
----------
- Update to allow updates in Debian > 12.0

29-08-2024
----------
- Fixed a crash with the Weather plugin (Météo)
- Jeedom 4.4 Required
- Debian 11 Required

27-08-2024
----------
- Support can be declined by entering "AucunSupport" in the hidden magic field at the bottom of the plugin configuration (lets you reinstall the dependencies on Debian 10)
- **BUT BE CAREFUL: FROM THE END OF SEPTEMBER, JEEDOM WILL SWITCH TO NODEJS 20, WHICH DOES NOT WORK ON DEBIAN 10, SO YOU WILL BE STUCK ANYWAY: MIGRATE!**

12-08-2024
-------
- Fixed the Warning level so that it is shown in color on Jeedom 4.4
- Aligned the log levels for the creation log (homebridge_start)
- If a light has no ON/OFF action but only a dimmer, ON/OFF in HomeKit now sets the brightness to 0 or to the max.
- Fixes for compatibility with HAP-NodeJS v1 and Homebridge v2
- Homebridge update 1.8.4
- Translations and updates to translations in English, German, Spanish, Italian, and Portuguese

04-07-2024
----------
- Fix for an empty room with just an alarm on Debian 12 PHP 8
  
03-07-2024
----------
- Homebridge 1.8.3
- No other change, just an update to state in the market that Debian 10 Buster is no longer supported.

12-06-2024
----------
- Shows a warning if you are still on Debian 10 Buster: from July 1, 2024, your system will no longer be supported, so you will no longer be able to get support for this plugin. Update to Debian 11.
- Added an alert in DebugInfo if your system has memory problems.
- Added an alert in the plugin configuration if your system has memory problems.

28-05-2024
----------
- Dependencies are no longer forced to install on buster after June 30, 2024 (end of buster support). The daemon can therefore keep running as it is without forcing the dependencies when libraries are updated. From that date, buster is no longer supported by the plugin, but it should keep working as is thanks to this change. Except for new installations on buster, but that should not happen.
- Fixed the information sent to Community when you click the icon: the debug information is now between ''' so that it is displayed as code.

20-05-2024
----------
- Homebridge 1.8.2
- Better handling of value conversions for 0-99 and 0-255 shutters.
- Better daemon stop.

14-04-2024
----------
- Better handling of the NodeJS and NPM versions and of the dependency monitoring for these versions.
- NPM update if needed.
- Fixed a log bug in the plugin's restore command.
- Changed the site used to generate the QR code: Google stopped its service.

11-03-2024
----------
- Reinstall button in the plugin configuration: better uninstallation before reinstalling.
- Debian Stretch (9) incompatibility alert during installation. Asks you to update (it is about time!).

18-02-2024
----------
- Changed the dependency parameters.
- Fixed the daemon stop, which might not wait for the daemon to be stopped

15-02-2024
----------
- Changed the way the dependency script is called: the arguments are now named instead of depending on their order. This changes nothing for most users.

14-02-2024
-------
- Code refactoring and various optimizations.
- Uses axios instead of request, which is deprecated.
- Homebridge 1.7.0 (no change).
- Support for the Boiler plugin.
- Removed the coloring: Core 4.4 will take care of it.
- Fixed action values with a comma that no longer went through (thermostat, etc.).
- Improved logs in case of an error.
- No need to restart the daemon any more when you change the log level in the plugin configuration: the information is sent directly to the daemon.
- 5 minutes after Jeedom's Daily cron, the plugin checks whether it regenerated the admin's key; if so, the daemon is restarted to avoid "Vous n'êtes pas autorisé à effectuer cette action" (You are not authorized to perform this action).
- For the same reason, the administrator used for calls to the Core is now chosen as follows:
	- If there is an administrator with the "Do not regenerate the key" box ticked, that one is used. (Precisely to avoid restarting the daemon every 3 months).
	- If there is a local administrator, that one is used.
	- Otherwise, an administrator with just the API enabled is used (as before).
	- If there is no administrator, a clear message is written in the log.
- The daemon listens on a random port except on Docker (8582) **to be opened if your Docker is external to Jeedom**!
- Added a queue to send the actions to Jeedom: they are sent one by one, in sequence and in chronological order. It keeps Jeedom from being overloaded when you say "Hey Siri, turn off all the lights" or run a large scene, for example.
- Improved handling of Shutters and motorized Windows.
- Community icon for Jeedom 4.4.
- Better monitoring of the homebridge process.
- Better stop of the homebridge process.
- Better handling of the interfaces when Jeedom is restored on a different system.
- Better dependency monitoring, with more parameters checked to decide whether the dependencies are OK.
- More information in Jeedom's Health page.
- Improved generation of the commands and eqLogic sent to the plugin: the daemon starts faster.
- Dependencies forced to IPv4

>Known issue: the "Programmable switch (Multi-value)" and "Binary programmable switch" generic types are still problematic.

05-01-2024
----------
- Requires at least NodeJS 18.15 in preparation for Homebridge 1.7.0 (dependencies are reinstalled if this is not the case)
- mqtt removed from the dependencies: not needed and loaded by another dependency.

31-10-2023
----------
- Dependencies only: change to avoid failing if the plugin does not run on jeedom.

30-09-2023
--------
- NodeJS 18

23-08-2023
----------
- Reverted the binary inversions because it is not very clear which values should be displayed (the core presence widget seems inverted compared with the core default widget)

22-08-2023
--------
- Removed the sendToApp -> sendToHomebridge migration (old migration no longer needed)
- Binary inversion is now taken into account on *Presence Occupation (Homebridge)* and *Presence* (it did not seem necessary before, but some people with IPX need it...)

17-07-2023
----------
- Homebridge 1.6.1 for everyone (not only those who reinstall the dependencies)

05-05-2023 - Dependencies only
----------
- Homebridge 1.6.1 (no change (update for people who use homebridge without jeedom + for plugin developers (not concerned)))
- Better comparison of alarm modes (in lowercase)
- Multiple motion sensors in the same device are renamed: the name of the Jeedom command is used (to better expose the Aqara FP2, for example)

21-04-2023
----------

- Better comparison of the config files to know whether a change comes from config-ui-x or jeedom (some systems add a special character at the end of the file and do not handle / in the same way)

03-04-2023
----------

- Small fix for ajax errors in Jeedom 4.4

24-02-2023
------

- **Big news**: platforms and accessories can be edited directly with config-ui-x, without copying them afterwards into the additional platforms and accessories as recommended before! WARNING: the bridge and the homebridge-jeedom or homebridge-config-ui-x platforms cannot be edited!!! only the additional ones (platforms and accessories).
- New homebridge_start log containing the beginning of the homebridge_daemon log (device creation) even if jeedom deleted the beginning of the log.
- Fixed an error message in the logs that had no consequence (on mode names, etc.).
- Added the number of devices and scenarios ticked for "Send in Homebridge" per room directly in the room list.
- The config-ui-x interface is now in the same language as the browser, no longer forced to French.
- Changed the camera import from the Surveillance Station plugin (Synology) because the plugin was modified

01-01-2023
----------------

- Support for the "Info/Light Luminosity" generic type, and documentation + light examples updated
- Fixed an error when there is no error stack
- Support for garage doors coming from hkControl
- Dependency installation time limit raised to 60 min
- Diagral_eOne plugin: with @mguyard's agreement, removed the mode configuration because his plugin already does it and there is no need to change it
- Fixed the activation of Programmable switches in the plugin interface.
- Fix for iOS 16+: when there were several switches in one device (Mode plugin, Up/Down/Stop on some shutters, camera recording, multiple switches in the same device, etc.), since iOS 16 they took the name of the device and no longer that of the switch's state command, because Apple had changed a behavior on their side. I now use ConfiguredName, which changes this name directly! However, it overwrites any name you may have set!
- The warning about HomeKit home hubs is hidden, because they are no longer announced on the network once you have migrated to the new HomeKit architecture in iOS 16.2
- Homebridge 1.6.0

**Known bug**

- The "Info/Programmable switches (Multi-value)" generic type -*only if you use multiple buttons!*- (if you have ; in the values) apparently has problems since iOS 16.2. I am looking for a solution.

24-08-2022
----------------

- The previous version is stored at each update, to help with users who say "since the last update" without knowing exactly which version they come from (shown at the top of the dependencies log)
- Better daemon monitoring


03-08-2022
----------------

- Authentication enabled by default in homebridge-config-ui-x (because they changed this and made it mandatory)
- Removed the automatic configuration of lights in zigbee2mqtt in preparation for an upcoming daemon change
- Zigbee2mqtt: the temperature generic type is removed from device_temperature (it makes no sense...)


27-07-2022
----------------

- Homebridge 1.5.0
- After restoring a jeedom backup, the list of network interfaces is checked for changes (restoration on another system). If the interface names have changed, they are removed from the selection. If no interface is left, the choice is reset.
- Added a reinstall button to reinstall only Homebridge and NodeJS (without repairing, so everything existing is kept).
- The "conso" plugin is excluded because its devices have more than 100 commands and homebridge does not like that.
- Added v4l2m2m compatibility to DebugInfo (video codec for Raspberry that replaces omx)
- Reworked the alert messages for repair, repair & reinstall and reinstall. Better handling of the "loading" during the repair, and the new homebridge name is updated through a refresh.
- The plugin's configurations are deleted if it is removed from jeedom
- Added a button to export the DebugInfo of a single device next to the device name when the log level is Debug or Info
- Better daemon_stop
- The dependency installation stops without doing the rest for some errors (quicker to see the error than to carry on for nothing)

01-06-2022
--------------------

- Ignores the devices of the mobile plugin, which can cause problems
- Spelling fixes
- homebridge 1.4.1
- On Raspberry Pi, support for the h264_v4l2m2m codec, which promises better performance; above all, omx is deprecated (and not 64-bit compatible). (you need to import the camera again or change the vcodec in the platform.)
- More details during the dependency installation between 70 and 80%
- Fix for thermostats with a negative temperature
- Uses NodeJS 16

14-04-2022
-------------------------------

**New features:**

- Complete translation into ES (gracias @Bull)
- Custom commands migrated directly into the device configuration (big change!!)
- Homebridge generic types migrated directly into the command's type (better for jeedom >4.2.5; for the others, the generic type may appear empty in the core's command screen)
- In testing: if jeedom uses https on the local network (before: not supported, now: still not recommended), the daemon ignores any certificate problems (and shows a warning)
- Support for "Weather Rain (homebridge)", "Weather Snow (homebridge)" and "Weather Min temperature" in Eve only!
- New Generic Type "Air quality (Custom index)(homebridge)" to define the air quality levels. MUST use the unit µg/m3 or ppb.
- The settings for alarms, thermostats, air quality (custom index), programmable buttons and garages/gates now appear dynamically when the generic type is chosen! no need to reload the window any more!
- In Debug mode: disabled devices are shown struck through in red in the room configuration (with an alert saying they will not be sent to homebridge)
- Disabled rooms are shown in red
- Added the link to the device configuration (in a new window)
- Removed the room name in front of the device (it was redundant) and sorted the devices by name in the rooms
- Rooms displayed as in 4.2, with colors and table mode
- Code simplification

>**Warning:** by default, a new room is no longer sent directly to Homebridge: you have to tick it (your previous choice is normally kept)

**Fixes:**

- The docker interface is no longer shown in the choice of interfaces homebridge sends to/listens on.
- Fix for the Zigbee2MQTT lamps of the ZigbeeLinker plugin. (generic types "Info/Lumière Etat (Binaire)" on the Etat command and "Lumière Etat" on the Luminosité command (value))
- Fix: when a repair is done on a system without a name, the bridge is still named Jeedom_...
- Support and fixes of the generic types for the MeteoFull plugin.
- Cosmetic and alignment changes.

11-04-2022
----------
- Absolutely nothing changed, I just clicked "publish on the market" again by accident...

20-03-2022
----------
- Fixed the migration of rooms that were never saved as being added automatically to homebridge. (for those who had not migrated yet; the others need to tick their rooms again)

28-02-2022
----------
- Fix for Jeedom 4.2.13 (force the API to be enabled)

16-02-2022
----------
- Jeedom version 4.0 MINIMUM!!! the plugin on a V3 will no longer receive updates and is no longer supported!

**New features:**

- Adaptive lighting (on bulbs that handle color temperature): in testing for now (feature in beta to check that all cases are covered, please give me feedback!), built-in test if the bulb has the right commands, two cases:
	- either the bulb turns on when the color temperature is changed: adaptive lighting has to be removed each time the bulb is turned off, otherwise it would turn itself back on!
	- or the bulb does not turn on when the color temperature is changed: the ideal situation! adaptive lighting can stay on all the time!
- Built-in test to see which case the bulb is in! This test changes the color temperature, then checks whether the bulb turned on.
- The list of HomeKit home hubs is cached, because you must have **at least one** to use adaptive lighting.
- "Enable the room" is now independent from the mobile app: a room enabled in homebridge is only enabled for homebridge!
- The generic type "Action/Door lock Button Close" is no longer required for locks (for electric strikes, for example)
- You can now use several normal "Switch" types in the same device! (the reference to the state in the commands is required, see the documentation, troubleshooting > Important point)
- The states defined for a garage door/gate can now be a string.
- If a garage/gate state has a value that is not defined in the configurable values, the state is "Stopped while opening". (To handle garages with an opening percentage)
- Homebridge 1.4.0
- Back to the "latest" version of homebridge-gsh instead of 2.2.0 (which was already the latest, but this makes it possible to get the next new version)
- Added translations: en_US (100% translated), pt_PT (100% translated, thanks @BLRPERES!), es_ES (56% translated) and de_DE (40% translated)

**Fixes:**

- Better handling of an alarm without modes.
- Fix for the Weather plugin: there were duplicate generic types in the official plugin.
- Fixed the state of thermostats when using es_ES, pt_PT or de_DE
- Cosmetic fix for the display of installed plugins for homebridge in 4.2
- Cosmetic fix for the display of the JSON alerts for additional platforms and accessories in 4.2
- Fixed a warning in the daemon log when all the logs were shown
- Fixed the Eve graphs when the device's serial contained a "/" (jMQTT or zigbee2mqtt, for example): the graphs were not displayed (if this happened to you, untick/restart the daemon/tick again and restart the daemon)
- Fix for the alarm plugins (official + verisure + diagralOne) when switching from Off to a mode other than the previously chosen one.


10-02-2022
----------

- The plugin version for Jeedom V3 is frozen at the stable of 17-12-2021. V3 will get no more plugin updates. End of support for V3. If you received this update, you are still on V3: upgrade to V4 at least as soon as possible!

17-12-2021
----------

- If a shutter has no state and only Up and/or Down and/or Stop buttons, switches are created for these buttons.
- Fixed images in 4.2 + copy and paste in debugInfo
- GenType compatibility with 4.2
- The "Water leak" generic type now works like the "Flood" generic type (it is a duplicate, but never mind...)
- Added mode 0 if no mode was found for the alarm (Home behaves better when the alarm generic types are used in an unusual way)
- No value is returned for the alarm if ALARM_ENABLE_STATE = 1 (Home behaves better when the alarm generic types are used in an unusual way)
- The shutter state can now be binary (and the shutter closing state too), and invertBinary is supported in this case as well.

08-12-2021
----------
- Homebridge 1.3.8
- Homebridge-gsh 2.2.0
- added --allow-releaseinfo-change to apt update to avoid errors when debian moves to another release

16-09-2021
----------
- Homebridge-gsh 2.1.0

18-08-2021
----------
- Debian 11 compatibility (uses node instead of nodejs)

17-08-2021
----------
- Homebridge 1.3.4 (using 'bonjour-hap' instead of 'ciao' until 'ciao' is ready)
- Support for a new homebridge-specific generic type "Info/Shutter State Closing (homebridge)", which handles shutters that report a closing percentage (100% = closed / 0% = open) instead of an opening one
- QR code displayed faster (cached)
- Code simplification if jeedom >3.2.1 (which is always the case, since the plugin requires 3.3.24)
- Support for multiple network interfaces: if there are several (other than tun), the plugin configuration lets you choose the interface on which homebridge's mDNS is published (beware of loops!!! only use it if the system bridges two networks!!!)
- Fixed a small thermostat display bug in the mode configuration
- Better display when the PIN code is wrong in the plugin
- Timeout raised from 3 to 7 seconds when checking github

16-03-2021
----------
- Fix for empty accessories

20-02-2021
----------
- Fixed the JSON validation when platforms and accessories are empty
- Spell checking disabled in the platforms and accessories text areas
- Changed the way the homebridge-jeedom plugin is installed to be compatible with npm 7
- homebridge kept at 1.1.7 until 1.3.x has been tested in beta

08-02-2021
-----------
- Fixed going back to No generic type when the generic type is a (homebridge) type in Safari.
- JSON validator in the additional platforms and accessories (required to save).
- Message in config.json so that users do not edit it directly and have it overwritten.
- The "heartbeat" is hidden in the plugin configuration, because it makes no sense without an eqLogic.
- Fix: a thermostat with only a setpoint (info+action) stays enabled

20-01-2021
-------------
- homebridge update 1.1.7
- New generic types to handle shutter tilt, either horizontal or vertical. (a state and an action)
	- Shutter State Horizontal Tilt (Homebridge)
	- Shutter Slider Horizontal Tilt (Homebridge)
	- Shutter State Vertical Tilt (Homebridge)
	- Shutter Slider Vertical Tilt (Homebridge)
- "scheduledBackupDisable" in config-ui-x: jeedom takes care of the backup, no need for it.
- Better fix for the NodeJS prefix problems.
- Fixed a command order problem for automatic Shutters and Windows.
- Added the HomePod mini to the list of recognized HomeKit home hubs.
- Fixed an error message when google does not answer for the creation of the QR code.
- Homebridge no longer receives jeedom events for commands of devices that are not sent to homebridge.
- Better indication of what the camera device is for in its room. The JSON is no longer shown there (use the import).
- Improved DebugInfo for the cache.
- Fix when the total (electricity) consumption is in Wh -> converted to kWh, and when the power is in kW -> converted to W
- Fixed light colors: should be much more accurate (and no longer red when it was white)
- Config-UI-X authentication: once enabled in the homebridge configuration, you can change it in Config-UI-X > three dots at the top right > User management. Your cookie may still be valid: log out of Config-UI-X (three-dot menu) to check.
- Added (?) in the configuration, in addition to the tooltip, to give more information about some features.
- Better, gentler daemon stop, to give homebridge time to write its cache if the system is too slow.

18-01-2021
----------
- Error message in the "homebridge" log when you add an additional platform with invalid JSON.
- The platform is added despite the invalid JSON error -> the daemon crashes, but at least you get an error message.
- Checks whether NodeJS is installed for dependances_info.

07-01-2021
----------
- New image in the market
- Icon without the plugin name (new standard)

23-12-2020
----------
- Fixed the description (multilingual) and the screenshots on the market

23&24-11-2020
-------------
- npm prefix fix only if npm exists on the machine

16&17-11-2020
----------
- Documentation updated on various points
- Spelling fixes.
- nodejs installation updated to 12.19.0 on arm6l (Mini+, raspberry 1, 2 or 0). not supported, but best effort.
- Fix for prefix problems on your installation (due to another plugin or a manual operation)
- Empty command log set to error level (bug when you click Test on another plugin's command) in the "homebridge" log
- Installation blocked on i386 32-bit buster.

06&07-11-2020
-------------
- Multiple camera-ffmpeg platforms are automatically merged into a single platform containing several cameras.
- Added the option not to add devices to homebridge automatically by default (see the plugin configuration).
- Button to import the cameras from the camera plugin (**if they have a "Stream URL"**; then check the import in the additional platforms! **Do not change the serialNumber afterwards, otherwise you will get a duplicate at the next import**).
- Button to import the cameras from the Hikvision plugin.
- Button to import the cameras from the Synology Surveillance Station plugin.
- The dependency installation automatically fixes some Linux package manager errors.
- The native debug logs of homebridge and its plugins now have their own button in the plugin configuration. This simplifies the log even in debug mode, makes it easier for users to read, and simplifies support with more concise logs.
- homebridge-config-ui-x is installed with the dependencies + button to open it. (install/uninstall/update plugins + restart homebridge + see whether the accessories work (handy for people who use homebridge-alexa or homebridge-gsh and have no iDevice)!)

>**_WARNING_: any configuration change made in this interface is not (yet) taken into account; it is just for testing for now!**

- Removed the option to migrate from **homebridge of the mobile plugin** to **standalone homebridge** (they were separated 3 years ago)
- Official end of support for Debian 8 Jessie.
- Homebridge updated to 1.1.6 and HAP-NodeJS to 0.7.9 (later versions cause problems for some people...)
- homebridge-alexa updated to the latest version
- homebridge-camera-ffmpeg updated to the latest version (built-in ffmpeg that supports audio with a native codec)
- Latest version of homebridge-config-ui-x installed
- Latest version of homebridge-gsh installed

>**_WARNING_: since version 2.0.0 of homebridge-camera-ffmpeg, the cameras are part of the Jeedom bridge!!! After the daemon restarts during this update, your cameras will appear twice in Home: delete the old one and keep the one linked to the Jeedom bridge. To tell them apart, tap the gear on the camera: under "Include in Favorites" you will see "Bridge >"**

![Exemple](https://raw.githubusercontent.com/NebzHB/jeedom_docs/master/plugins/homebridge/images/exemple.jpg){:width="300px"}
**Example of a camera to KEEP during the migration!**

- To help you make this change, a short guide appears in the plugin configuration the first time IF the daemon is running AND you have cameras AND you have not confirmed it yet.

![ProcedureMigrationCameras](../images/migrationCameras.png){:height="300px"}

>**_WARNING_: if you have stream problems after the migration, change the camera's name in the additional platforms and restart the daemon**



30-07-2020
----------
- jeedom prepared for the upgrade (this does not mean it will arrive on August 1st ;) there are still things to debug)

11&12-05-2020
-------------
- Prepared support for the built-in FFMPEG if homebridge-camera-ffmpeg >= 0.1.17 (if not set in videoProcessor in the additional platform)
- audio:true added, when applicable, to the camera configuration suggested in the room.
- Changed the custom configuration priorities for alarm and thermostat (pre-configuration in the alarm plugins).
- The modes are shown again for verisure so that users can change the pre-configuration.
- **_WARNING_: after 30-06-2020, the plugin will no longer be compatible with Debian Jessie (8). This is already partly the case, but for people who have not updated for a long time, the plugin might still have worked...**

> https://community.jeedom.com/t/homebridge-et-tous-mes-plugins-utilisant-nodejs-fin-de-support-de-debian-8-jessie-le-30-juin/26999

- **_WARNING_: 32-bit x86 systems have not been supported by NodeJS12 for a while, so installing the dependencies is now impossible in this case, with a clear message.**

27&28-04-2020
-------------
- Worked around a jeedom repo problem

19-04-2020
-------------
- Fixed the framerate and size estimates of the cameras in the JSON suggested
- Fix when cameras have no image capture URL but only an rtsp stream in the JSON suggested
- Fixed RPi detection so that OMX is suggested as the camera codec in the JSON suggested
- Preset alarm and thermostat modes for third-party plugins (Verisure, for example)
- Fixed the dependency installation on old systems and on smart

30-03-2020
-------------

- Fixed the branch in DebugInfo
- Fixed the orange colors in the dropdown lists for motorized Windows + CO
- The font of the logs is now monospaced
- New, clearer dependency log system: you can see right away whether there is a problem or not


13-02-2020
-------------

- Uses the core's event filtering method (via the homebridge::event cache) (event::changes) so that events on commands without a generic type are no longer received (less processing and simpler logs, especially for people who have blea and unifi or any plugin that updates a lot)
- The branch is shown in the dependencies
- System info line at the start of the dependency installation
- fixed "copy all" in debugInfo

28-01-2020
-------------

- Clearer logs in the daemon
- Architecture in DebugInfo
- Debug information shown at the start of the dependency installation
- Checks whether npm exists before installing/uninstalling a plugin for homebridge

17-01-2020
-------------

- Fixed an error when $eqLogicToSave is empty
- All the generic types are shown (even Alarm, Camera, Mode, Weather, etc.)
- The alarm mode configuration is shown even without the alarm plugin (needs a refresh after setting Action/Alarm Mode and saving)
- The generic type "Air Quality (AQI) (Homebridge)" is now in the Environment category
- Homebridge-specific generic types are shown in orange again (it worked in V3) in V4

09-01-2020
-------------

- Fixed error 500 when installing a plugin for homebridge
- The daemon starts in Insecure mode if there is a config for google-smarthome (like alexa)

02-01-2020
-------------

- Better calculation of the camera resolution (fewer 0s) for the camera JSON, and "UNKNOWN PLEASE SEE CAM DOCUMENTATION" if the information cannot be found.
- nodejs v12 also installed on i686 32-bit. (reverted on 03-01-2020)
- Fix for a core bug when object_id = -1.
- Added the V4 tag to info.json so that it appears in the market.
- Improved installation (package-lock.json removed and www-data:www-data rights restored on the node_modules folder).
- avahi is disabled at system startup only on smart (for the bug where it boots in 1970) and no longer on other systems.
- Additional platforms: if a field in a platform contains | in its value, it does not work (because of the platform separator). As a workaround, you can put [pipe] in the field. In that case it works! (for homebridge-nest).
- Fix for lights that use Info/Lumière Etat (binaire) and Info/Lumière Etat, in the special case where Info/Lumière Etat (binaire) comes after Info/Lumière Etat in the order of the commands
- Fix for push buttons (the switch goes back to off automatically after being turned on)
- Added the generic types Info/Generic valve Duration and Info/Generic valve Remaining Duration for valves in Eve


30-12-2019
-------------

- No change, version released to align a line break with the beta


10-12-2019
-------------

- workaround for a change in the mode plugin

15-10-2019
-------------

- V4 compatibility updates (design)

09-09-2019
-------------

- minimum jeedom version: 3.3.24 (for V4 compatibility)

06-09-2019
-------------

- fix for i386 (i686) 32-bit (installs version 8)

v1.4.9 (28&29-08-2019) (and the few days that followed...)
-------------

- limit changed to 149 devices
- HomeKit home hub detection + alert if there is none (to say that remote access is impossible)
- buster and nodejs12 compatibility (+ on smart)


v1.4.8 (22&23-03-2019) + (29&30-03-2019)
-------------

- BugFix: removing a (homebridge) generic type
- BugFix: --allow-unauthenticated for the unsigned package on repo.jeedom on smart

v1.4.7 (28&29-01-2019)
-------------

- Added the CO (carbon monoxide) generic type
- Better removal of the global homebridge-alexa to avoid a conflict with the existing one
- Homebridge updated to 0.4.46


v1.4.6 (09&10-01-2019)
-------------

- Documentation moved to a centralized documentation
- Fixes in the documentation

v1.4.5 (23&24-11-2018)
-------------

- Removed the Humidity type for the new item of the Thermostat plugin (useless because it links to another item)
- Fixed a bug on the generic type Info/Battery charging
- Added a CO2 detector to the air quality accessory for CO2, triggered at >=1400ppm
- Detects a Raspberry, and whether the conditions for using h264_omx are met when there is a camera
- Fixed a bug on the Info/Generic generic type of type Other: now shown in Eve (for UPSAPC)
- Nuki fix: the electric strike no longer has to be a switch + status fix
- Fixed the CO2 thresholds to match Netatmo
- Support for the info/Noise (dB) generic type + noise rating (based on the Netatmo thresholds)
- Fixed a dependency installation bug on old architectures (arm6l)
- Homebridge updated to 0.4.45

v1.4.4 (18&19-10-2018)
-------------

- New types:
	- Siren (configured as an alarm without a mode)
	- Motorized window
- Thermostat or alarm modes that are not configured are hidden.
- Better Jeelink integration for alarm and thermostat.
- Automatic configuration of the Nuki lock

v1.4.3 (05&06-09-2018)
-------------

- New Valve types:
	- Tap
	- Irrigation
	- Generic valve (shown as a tap in Home, but different in Eve)
- New Fan type (On/Off, or with a percentage speed control)
- Better display of Info/Generic
- www-data added to the video group (access to hardware acceleration)
- The videoProcessor of the cameras can be forced (ffmpeg or avconv)
- Small interface to manage the homebridge-* npm modules installed on the system (except Alexa and camera-ffmpeg, which are already installed)
- Documentation update + English translations (the next day) + Spanish translations (gracias a Bull!)
- An accessory can be renamed directly in Jeedom (nickname)
- Cosmetic changes in the plugin's rooms; the "Send in Homebridge" checkbox is now in front of the device name.

v1.4.2 (02&03-07-2018)
-------------

- Faster dependency installation.

- Homebridge version update, less compiling, no more special characters at the beginning of the logs

- Fixed docker detection with the latest Cores (Docker -> docker)

- preparation for the automatic configuration of cameras based on the camera plugin, configuration shown.

- preparation for handling lists for thermostats

- homebridge-alexa is pre-installed: all that is left is to add the configuration to the additional platforms.

- Mode plugin integration: one switch is created per mode (they are mutually exclusive). Makes possible: "Hey Siri, turn on vacation mode". If you turn an active switch off, the jeedom action "Mode Précédent" (previous mode) is run.

v1.4.1 (24&25-04-2018)
-------------

- Weather, Darksky and METAR plugins partly compatible (temperature and humidity in Home) (more information in Elgato Eve! (pressure, wind speed and direction, UV index, etc.))

- Smart compatibility under Stretch

- CO2 Generic Type with an air quality graph in Eve

- Fixed a bug when Jeedom returns "" in a numeric info command.

- Update for compatibility with Jeedom Core 3.2.x

> Warning: this update must be done AFTER updating to Jeedom Core 3.2.x so that the existing data is migrated to the Core's new generic type system.

v1.4.0 (22&23-03-2018)
-------------

- Documentation in the new format + updated by @BPhoque

- Better code to generate the QR code (in php).

- Several labels changed in the plugin configuration.

- New homebridge-specific type: "Occupancy", slightly different from "motion" in Home and Eve; it is clearer to show a presence, for example (rather than a movement).

- New homebridge-specific type: "Online", which shows the component as "No Response" in Home when its value is 0.

- New homebridge-specific type: "Push button", which is actually a switch that turns itself off. It can be linked to any action command of type "other".

- Support for the Action/Generic generic type for action commands of type "Default" only. (Like a push button).

- Support for camera commands as push buttons (Up, Down, Left, Right, Zoom in, Zoom out, Preset) and for recording as a switch.

- Better handling of the Speaker type (when there is no Mute).

- Automatic support for the TheKeys lock.

- "Outlet" and "Switch" types separated.

- Outlets in Jeedom are now real outlets in Homebridge.

- Jeedom scenarios are added as switches in Homebridge (if selected in the configuration).

- "Pressure" component changed to appear better in Eve.

- Programmable switches make their debut in HomeKit.

    - Programmable switch (Multi-value) (Homebridge):
        - A switch with one info command that contains several values depending on the type of click. ("click", "double_click", "long_click"

    - Binary programmable switch (Single click) (Homebridge):
        - A switch where the info command is binary and corresponds to a single click on the button.
    - Binary programmable switch (Double click) (Homebridge):
        - A switch where the info command is binary and corresponds to a double click on the button.
    - Binary programmable switch (Long click) (Homebridge):
        - A switch where the info command is binary and corresponds to a long click on the button.
 
- Docker compatibility (Alpha): (still no support), but some changes were made to make the plugin easier to use in the official Jeedom Docker in "Host" network mode.

- Graphs shown in the Eve app (Alpha support). Works for the following types:

    - Temperature (each data point is an average of the previous 10 minutes)
    - Humidity (each data point is an average of the previous 10 minutes)
    - Pressure (each data point is an average of the previous 10 minutes)
    - Door or Window
    - Motion
    - Electric power (each data point is an average of the previous 10 minutes)

> This is Alpha support, just because it is fun :) The graphs were developed by reverse engineering the Elgato Eve components, so there may be inconsistencies. The graph data is what was collected while the Homebridge daemon was running, so some information may be missing. The graphs are for information only. Apart from the first three types, which can be in the same device, the others cannot be combined (you have to stick to the Elgato products).

> Graphs need data to appear. If you see nothing the first time, close the Eve app completely, then open it again so that it refreshes the components.

v1.3.5 (12-12-2017)
------------------
- It is no longer necessary to select the user
- Actions no longer need to refer to the state they are linked to, except for multi-outlets or multi-relays (split)
- QR code to set up the bridge (careful: cameras and additional platforms must still scan the PIN)
- Nicer configuration page
- An error is shown if the internal address uses https
- Homebridge updated to 0.4.32 and HAP-Nodejs to 0.4.36

v1.3.4 (29-11-2017)
-------------------
- Rewrote the way thermostats work, more logical :)
- Additional accessories, to install Homebridge plugins that only publish an accessory
- Documentation update.
- Bug fixes

v1.3.3 (13-11-2017)
-------------------
- Documentation changes
- Support for the Open and Close actions for garage doors.
- DebugInfo now shows the accessory creation log (if it has not been truncated yet)

v1.3.2 (09, 10 and 12-11-2017)
---------------------
- Merged file for the documentation
- Another inversion bug fixed
- Fixed the Siri bug with "Open all the living room shutters"
- Better repair and reinstallation
- Documentation fixed

v1.3.1 (31-10-2017)
---------------
- invertBinary bug on presence without inversion
- Documentation update
- Nuki lock compatibility

v1.3 (30-10-2017)
------------------
- Plugin separated from the Mobile App plugin.
- The configuration of the Mobile App plugin is carried over if it is installed.
- Better repair and more thorough installation to avoid various problems.
- Documentation completely rewritten and adapted by @bphoque, nearly 60 A4 pages!!!
- "Info/Generic" type supported for Jeedom infos of type Numeric, Binary and Other, in the Eve app only (not available in "Home" yet).

>Do not change this type in Jeedom while Homebridge is running

- The generic types "Info/Shock", "Info/Wind (direction)", "Info/Wind (speed)", "Info/Rain (mm/h)", "Info/Rain (accumulation)", "Info/Pressure" and "Info/Sound (dB)" are handled as "Info/Generic" and shown in Eve.
- Lights: fixed for some plugins (see the forum announcement)
> If you had a Philips Hue v1 bridge, you now have access to HomeKit.
- Alarm: the modes can be linked to HomeKit's fixed modes: Away, Night, Home, Off. Works for reading AND control.
- Thermostat: (works better in Eve): the setpoint temperature works, and the modes can be linked to HomeKit's fixed modes: Heat, Cool. As the control is done in Jeedom, the auto mode is useless in HomeKit. The status is in a generic field (visible in Eve) (this makes it possible to link the modes and gain a feature instead of simply showing you that your heating is heating). The lock also appears in Eve.
- New plugin design, simpler: no need to choose the plugins to send to Homebridge any more; the choice is now made per device.
- "DebugInfo" window (with the "info" or "debug" log level) to provide important details of your configuration when you ask for help on the forum (on request).
- Invisible devices are added to Homebridge as long as "Send in Homebridge" is ticked.
- Delay on light, shutter and volume sliders; otherwise every value was sent to Jeedom. They are now sent only once the slider in Home has not moved for 500 ms.
- Official Tamper Generic Type supported (binary).
- The garage door states (Open (255), Opening (254), Stopped (253), Closing (252), Closed (0)) can be customized with other values.
- Homebridge-specific types: I can now create types specific to Homebridge. They are not part of the core (like the generic types) but complement them. However, they have to be set manually in the plugin (the generic types are still the main ones; these types are an addition for generic types that do not exist).
- New Homebridge-specific types:
    - Faulty status (binary: 0:no/ 1:yes -> can be mapped to a binary representing, for example, a dead node in Z-Wave).
    - Active status (binary: 0:no/ 1:yes -> can be mapped to the "online" status of a Xiaomi Yeelight, for example).
- Speakers: should work automatically with the Sonos plugin, for example (to be tested). The types are:
    - Info/Speaker Mute (binary)
    - Info/Speaker Volume (percentage)
    - Action/Speaker Mute
    - Action/Speaker UnMute
    - Action/Speaker Toggle Mute (either Toggle or Mute/Unmute; both choices are possible separately)
    - Action/Speaker Volume (typically a slider)

>Info/Speaker Mute is required; it is strange, but HomeKit demands it.

v1.2.1
--------
- Bugfix: Window sensors
- Bugfix: Somfy shutters
- Bugfix: Electricity consumption failing on Z-Wave components
- Bugfix: Charging state for battery-powered devices

v1.2.0
-------
- Stable release

v1.1.4
----
- Bugfix: unregister Accessories in case of an error
- Homebridge & HAP-NodeJS update
- Bugfix: Temperature isNaN -> 0
- first support for Tamper
- Bugfix: Null or Undefined values are no longer sent to HomeKit
    
v1.1.2
----
- Basic alarm support: needs a configuration in the plugin to map the NIGHT, AWAY and HOME modes to Jeedom ALARM_SET_MODE
    
v1.1.1
--------
- Bugfix: Cached values restored on restart
- Bugfix: Light sensor values kept within limits

v1.1.0
--------
- Support for Homebridge Platforms in expert mode (Cameras, other...)
- Code documentation
- Feature freeze, debugging needed before a stable version

v1.0.27
---------
- Simplified adding/removing services
- Started solving the LightBulbs problems, not finished yet

v1.0.26
----------
- Battery percentage handled through the "BATTERY" generic type
- If < 20%, a "LowBattery" flag is set in HomeKit to be shown in Home/Eve/...
- The "charging" state is set to "not chargeable" for now, because we need to see how it is handled in Jeedom

v1.0.25
--------
- Code cleanup and simplification
- Better handling of services when they change (generic types changed)

v1.0.24
----------
- Optimization (loops stop once the item is found, faster on large installations)

v1.0.23
--------
- if a shutter is 95% open, show 100% in Home (mechanical wear, recalibration)

v1.0.22
--------
- Doorbells prepared for future HomeKit support by Apple

v1.0.21
----------
- Fixed Lock handling: they work
*!!! if you use an iPad as a HomeKit home hub, remember to disable Siri so that nobody can shout "Siri, open the front door" through the letterbox (it has happened!) !!!*

v1.0.20
-------
- Clearer and more verbose logs when creating the Characteristics

v1.0.19
---------
- Support for garage doors/barriers. Use only BARRIER_STATE or GARAGE_STATE (handled the same way, states 255,254,253,252,0) and GB_TOGGLE

v1.0.18
--------
- OPENING and OPENING_WINDOW types combined, because they are the same type in Homebridge.
- Added the Model (name of the eqLogic type) and the Serial Number (object ID + logical ID) in Homebridge.

v1.0.17
--------
- The debug level of the Mobile App plugin is taken into account (save the level and restart the daemon to apply it)
- Code simplification (removed useless things such as creating an http server)

v1.0.16
--------
- debug mode added to the platform; it will be linked to the plugin's status.
- Log messages translated into French, more verbose, clearer and more detailed, to help you even better if there is a problem.
- Changed what the UUIDs are made of: only the Jeedom ID and the device name (the Jeedom room used to be included).

>This means that when you install this version, your devices in Home disappear and come back in the default room (and your scenes and automations break).

    - On the bright side: you can now move devices to another room in Jeedom without losing them in Home. Unfortunately, they will not move in Home (not implemented in Homebridge).
    - for now I kept the device name in the identifier, because renaming a device in Jeedom would break everything in Home (for now) anyway.
- Changed the long-polling delay to optimize systems with fewer state changes.
- Changed how it works. The device states are now read when the plugin starts and updated in real time at each change in Jeedom or Home. Fewer requests to the Jeedom API, shorter response times in Home.
- Added a cleanup step after the Jeedom devices are added to Homebridge: everything that was not added/changed is deleted from Homebridge (if you made a device invisible or deleted it in Jeedom, for example).
- Removed the Regenerate the configuration file button: no longer needed; when you save the configuration, the file is regenerated automatically and the daemon restarted.
- Removed the Clear cache button: no longer needed; devices are deleted individually.

>If you still have a problem with a device: untick "Send to Homebridge" | restart the daemon | tick "Send to Homebridge" | restart the daemon: it is recreated cleanly (and in Home's default room).

- Added warnings and caution messages when you get close to the fateful number of 100 accessories sent to Homebridge (HomeKit does not support more than 100 accessories).
- When the daemon starts, checks that avahi-daemon and dbus are running; if not, starts them.
- When installing the dependencies, sets avahi-daemon and dbus to enabled if they are not.
- Various fixes, simplifications and optimizations.
    

