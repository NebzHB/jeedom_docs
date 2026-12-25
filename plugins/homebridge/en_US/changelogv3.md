---
layout: default
lang: en_US
title: Homebridge plugin - Changelog
description: Homebridge plugin changelog
---

Changelog
=========

25-02-2022
----------

* Fixed apt-get update for old systems. Reminder: V3 is no longer updated! switch to jeedom v4 at least to enjoy the new features!

10-02-2022
----------

* The plugin version for Jeedom V3 is frozen at the stable of 17-12-2021. V3 will get no more plugin updates. End of support for V3. If you received this update, you are still on V3: upgrade to V4 at least as soon as possible!

17-12-2021
----------

* If a shutter has no state and only Up and/or Down and/or Stop buttons, switches are created for these buttons.
* Fixed images in 4.2 + copy and paste in debugInfo
* GenType compatibility with 4.2
* The "Water leak" generic type now works like the "Flood" generic type (it is a duplicate, but never mind...)
* Added mode 0 if no mode was found for the alarm (Home behaves better when the alarm generic types are used in an unusual way)
* No value is returned for the alarm if ALARM_ENABLE_STATE = 1 (Home behaves better when the alarm generic types are used in an unusual way)
* The shutter state can now be binary (and the shutter closing state too), and invertBinary is supported in this case as well.

08-12-2021
----------
* Homebridge 1.3.8
* Homebridge-gsh 2.2.0
* added --allow-releaseinfo-change to apt update to avoid errors when debian moves to another release

16-09-2021
----------
* Homebridge-gsh 2.1.0

18-08-2021
----------
* Debian 11 compatibility (uses node instead of nodejs)

17-08-2021
----------
* Homebridge 1.3.4 (using 'bonjour-hap' instead of 'ciao' until 'ciao' is ready)
* Support for a new homebridge-specific generic type "Info/Shutter State Closing (homebridge)", which handles shutters that report a closing percentage (100% = closed / 0% = open) instead of an opening one
* QR code displayed faster (cached)
* Code simplification if jeedom >3.2.1 (which is always the case, since the plugin requires 3.3.24)
* Support for multiple network interfaces: if there are several (other than tun), the plugin configuration lets you choose the interface on which homebridge's mDNS is published (beware of loops!!! only use it if the system bridges two networks!!!)
* Fixed a small thermostat display bug in the mode configuration
* Better display when the PIN code is wrong in the plugin
* Timeout raised from 3 to 7 seconds when checking github

16-03-2021
----------
* Fix for empty accessories

20-02-2021
----------
* Fixed the JSON validation when platforms and accessories are empty
* Spell checking disabled in the platforms and accessories text areas
* Changed the way the homebridge-jeedom plugin is installed to be compatible with npm 7
* homebridge kept at 1.1.7 until 1.3.x has been tested in beta

08-02-2021
-----------
* Fixed going back to No generic type when the generic type is a (homebridge) type in Safari.
* JSON validator in the additional platforms and accessories (required to save).
* Message in config.json so that users do not edit it directly and have it overwritten.
* The "heartbeat" is hidden in the plugin configuration, because it makes no sense without an eqLogic.
* Fix: a thermostat with only a setpoint (info+action) stays enabled

20-01-2021
-------------
* homebridge update 1.1.7
* New generic types to handle shutter tilt, either horizontal or vertical. (a state and an action)
	* Shutter State Horizontal Tilt (Homebridge)
	* Shutter Slider Horizontal Tilt (Homebridge)
	* Shutter State Vertical Tilt (Homebridge)
	* Shutter Slider Verticale Tilt (Homebridge)
* "scheduledBackupDisable" in config-ui-x: jeedom takes care of the backup, no need for it.
* Better fix for the NodeJS prefix problems.
* Fixed a command order problem for automatic Shutters and Windows.
* Added the HomePod mini to the list of recognized HomeKit home hubs.
* Fixed an error message when google does not answer for the creation of the QR code.
* Homebridge no longer receives jeedom events for commands of devices that are not sent to homebridge.
* Better indication of what the camera device is for in its room. The JSON is no longer shown there (use the import).
* Improved DebugInfo for the cache.
* Fix when the total (electricity) consumption is in Wh -> converted to kWh, and when the power is in kW -> converted to W
* Fixed light colors: should be much more accurate (and no longer red when it was white)
* Config-UI-X authentication: once enabled in the homebridge configuration, you can change it in Config-UI-X > three dots at the top right > User management. Your cookie may still be valid: log out of Config-UI-X (three-dot menu) to check.
* Added (?) in the configuration, in addition to the tooltip, to give more information about some features.
* Better, gentler daemon stop, to give homebridge time to write its cache if the system is too slow.

18-01-2021
----------
* Error message in the "homebridge" log when you add an additional platform with invalid JSON.
* The platform is added despite the invalid JSON error -> the daemon crashes, but at least you get an error message.
* Checks whether NodeJS is installed for dependances_info.

07-01-2021
----------
* New image in the market
* Icon without the plugin name (new standard)

23-12-2020
----------
* Fixed the description (multilingual) and the screenshots on the market

23&24-11-2020
-------------
* npm prefix fix only if npm exists on the machine

16&17-11-2020
----------
* Documentation updated on various points
* Spelling fixes.
* nodejs installation updated to 12.19.0 on arm6l (Mini+, raspberry 1, 2 or 0). not supported, but best effort.
* Fix for prefix problems on your installation (due to another plugin or a manual operation)
* Empty command log set to error level (bug when you click Test on another plugin's command) in the "homebridge" log
* Installation blocked on i386 32-bit buster.

06&07-11-2020
-------------
* Multiple camera-ffmpeg platforms are automatically merged into a single platform containing several cameras.
* Added the option not to add devices to homebridge automatically by default (see the plugin configuration).
* Button to import the cameras from the camera plugin (**if they have a "Stream URL"**; then check the import in the additional platforms! **Do not change the serialNumber afterwards, otherwise you will get a duplicate at the next import**).
* Button to import the cameras from the Hikvision plugin.
* Button to import the cameras from the Synology Surveillance Station plugin.
* The dependency installation automatically fixes some Linux package manager errors.
* The native debug logs of homebridge and its plugins now have their own button in the plugin configuration. This simplifies the log even in debug mode, makes it easier for users to read, and simplifies support with more concise logs.
* homebridge-config-ui-x is installed with the dependencies + button to open it. (install/uninstall/update plugins + restart homebridge + see whether the accessories work (handy for people who use homebridge-alexa or homebridge-gsh and have no iDevice)!)

>**_WARNING_: any configuration change made in this interface is not (yet) taken into account; it is just for testing for now!**

* Removed the option to migrate from **homebridge of the mobile plugin** to **standalone homebridge** (they were separated 3 years ago)
* Official end of support for Debian 8 Jessie.
* Homebridge updated to 1.1.6 and HAP-NodeJS to 0.7.9 (later versions cause problems for some people...)
* homebridge-alexa updated to the latest version
* homebridge-camera-ffmpeg updated to the latest version (built-in ffmpeg that supports audio with a native codec)
* Latest version of homebridge-config-ui-x installed
* Latest version of homebridge-gsh installed

>**_WARNING_: since version 2.0.0 of homebridge-camera-ffmpeg, the cameras are part of the Jeedom bridge!!! After the daemon restarts during this update, your cameras will appear twice in Home: delete the old one and keep the one linked to the Jeedom bridge. To tell them apart, tap the gear on the camera: under "Include in Favorites" you will see "Bridge >"**

![Exemple](https://raw.githubusercontent.com/NebzHB/jeedom_docs/master/plugins/homebridge/images/exemple.jpg){:width="300px"}
**Example of a camera to KEEP during the migration!**

* To help you make this change, a short guide appears in the plugin configuration the first time IF the daemon is running AND you have cameras AND you have not confirmed it yet.

![ProcedureMigrationCameras](../images/migrationCameras.png){:height="300px"}

>**_WARNING_: if you have stream problems after the migration, change the camera's name in the additional platforms and restart the daemon**



30-07-2020
----------
* jeedom prepared for the upgrade (this does not mean it will arrive on August 1st ;) there are still things to debug)

11&12-05-2020
-------------
* Prepared support for the built-in FFMPEG if homebridge-camera-ffmpeg >= 0.1.17 (if not set in videoProcessor in the additional platform)
* audio:true added, when applicable, to the camera configuration suggested in the room.
* Changed the custom configuration priorities for alarm and thermostat (pre-configuration in the alarm plugins).
* The modes are shown again for verisure so that users can change the pre-configuration.
* **_WARNING_: after 30-06-2020, the plugin will no longer be compatible with Debian Jessie (8). This is already partly the case, but for people who have not updated for a long time, the plugin might still have worked...**

> https://community.jeedom.com/t/homebridge-et-tous-mes-plugins-utilisant-nodejs-fin-de-support-de-debian-8-jessie-le-30-juin/26999

* **_WARNING_: 32-bit x86 systems have not been supported by NodeJS12 for a while, so installing the dependencies is now impossible in this case, with a clear message.**

27&28-04-2020
-------------
* Worked around a jeedom repo problem

19-04-2020
-------------
* Fixed the framerate and size estimates of the cameras in the JSON suggested
* Fix when cameras have no image capture URL but only an rtsp stream in the JSON suggested
* Fixed RPi detection so that OMX is suggested as the camera codec in the JSON suggested
* Preset alarm and thermostat modes for third-party plugins (Verisure, for example)
* Fixed the dependency installation on old systems and on smart

30-03-2020
-------------

* Fixed the branch in DebugInfo
* Fixed the orange colors in the dropdown lists for motorized Windows + CO
* The font of the logs is now monospaced
* New, clearer dependency log system: you can see right away whether there is a problem or not


13-02-2020
-------------

* Uses the core's event filtering method (via the homebridge::event cache) (event::changes) so that events on commands without a generic type are no longer received (less processing and simpler logs, especially for people who have blea and unifi or any plugin that updates a lot)
* The branch is shown in the dependencies
* System info line at the start of the dependency installation
* fixed "copy all" in debugInfo

28-01-2020
-------------

* Clearer logs in the daemon
* Architecture in DebugInfo
* Debug information shown at the start of the dependency installation
* Checks whether npm exists before installing/uninstalling a plugin for homebridge

17-01-2020
-------------

* Fixed an error when $eqLogicToSave is empty
* All the generic types are shown (even Alarm, Camera, Mode, Weather, etc.)
* The alarm mode configuration is shown even without the alarm plugin (needs a refresh after setting Action/Alarm Mode and saving)
* The generic type "Air Quality (AQI) (Homebridge)" is now in the Environment category
* Homebridge-specific generic types are shown in orange again (it worked in V3) in V4

09-01-2020
-------------

* Fixed error 500 when installing a plugin for homebridge
* The daemon starts in Insecure mode if there is a config for google-smarthome (like alexa)

02-01-2020
-------------

* Better calculation of the camera resolution (fewer 0s) for the camera JSON, and "UNKNOWN PLEASE SEE CAM DOCUMENTATION" if the information cannot be found.
* nodejs v12 also installed on i686 32-bit. (reverted on 03-01-2020)
* Fix for a core bug when object_id = -1.
* Added the V4 tag to info.json so that it appears in the market.
* Improved installation (package-lock.json removed and www-data:www-data rights restored on the node_modules folder).
* avahi is disabled at system startup only on smart (for the bug where it boots in 1970) and no longer on other systems.
* Additional platforms: if a field in a platform contains | in its value, it does not work (because of the platform separator). As a workaround, you can put [pipe] in the field. In that case it works! (for homebridge-nest).
* Fix for lights that use Info/Lumière Etat (binaire) and Info/Lumière Etat, in the special case where Info/Lumière Etat (binaire) comes after Info/Lumière Etat in the order of the commands
* Fix for push buttons (the switch goes back to off automatically after being turned on)
* Added the generic types Info/Generic valve Duration and Info/Generic valve Remaining Duration for valves in Eve


30-12-2019
-------------

* No change, version released to align a line break with the beta


10-12-2019
-------------

* workaround for a change in the mode plugin

15-10-2019
-------------

* V4 compatibility updates (design)

09-09-2019
-------------

* minimum jeedom version: 3.3.24 (for V4 compatibility)

06-09-2019
-------------

* fix for i386 (i686) 32-bit (installs version 8)

v1.4.9 (28&29-08-2019) (and the few days that followed...)
-------------

* limit changed to 149 devices
* HomeKit home hub detection + alert if there is none (to say that remote access is impossible)
* buster and nodejs12 compatibility (+ on smart)


v1.4.8 (22&23-03-2019) + (29&30-03-2019)
-------------

* BugFix: removing a (homebridge) generic type
* BugFix: --allow-unauthenticated for the unsigned package on repo.jeedom on smart

v1.4.7 (28&29-01-2019)
-------------

* Added the CO (carbon monoxide) generic type
* Better removal of the global homebridge-alexa to avoid a conflict with the existing one
* Homebridge updated to 0.4.46


v1.4.6 (09&10-01-2019)
-------------

* Documentation moved to a centralized documentation
* Fixes in the documentation

v1.4.5 (23&24-11-2018)
-------------

* Removed the Humidity type for the new item of the Thermostat plugin (useless because it links to another item)
* Fixed a bug on the generic type Info/Battery charging
* Added a CO2 detector to the air quality accessory for CO2, triggered at >=1400ppm
* Detects a Raspberry, and whether the conditions for using h264_omx are met when there is a camera
* Fixed a bug on the Info/Generic generic type of type Other: now shown in Eve (for UPSAPC)
* Nuki fix: the electric strike no longer has to be a switch + status fix
* Fixed the CO2 thresholds to match Netatmo
* Support for the info/Noise (dB) generic type + noise rating (based on the Netatmo thresholds)
* Fixed a dependency installation bug on old architectures (arm6l)
* Homebridge updated to 0.4.45

v1.4.4 (18&19-10-2018)
-------------

* New types:
	* Siren (configured as an alarm without a mode)
	* Motorized window
* Thermostat or alarm modes that are not configured are hidden.
* Better Jeelink integration for alarm and thermostat.
* Automatic configuration of the Nuki lock

v1.4.3 (05&06-09-2018)
-------------

* New Valve types:
	* Tap
	* Irrigation
	* Generic valve (shown as a tap in Home, but different in Eve)
* New Fan type (On/Off, or with a percentage speed control)
* Better display of Info/Generic
* www-data added to the video group (access to hardware acceleration)
* The videoProcessor of the cameras can be forced (ffmpeg or avconv)
* Small interface to manage the homebridge-* npm modules installed on the system (except Alexa and camera-ffmpeg, which are already installed)
* Documentation update + English translations (the next day) + Spanish translations (gracias a Bull!)
* An accessory can be renamed directly in Jeedom (nickname)
* Cosmetic changes in the plugin's rooms; the "Send in Homebridge" checkbox is now in front of the device name.

v1.4.2 (02&03-07-2018)
-------------

* Faster dependency installation.

* Homebridge version update, less compiling, no more special characters at the beginning of the logs

* Fixed docker detection with the latest Cores (Docker -> docker)

* preparation for the automatic configuration of cameras based on the camera plugin, configuration shown.

* preparation for handling lists for thermostats

* homebridge-alexa is pre-installed: all that is left is to add the configuration to the additional platforms.

* Mode plugin integration: one switch is created per mode (they are mutually exclusive). Makes possible: "Hey Siri, turn on vacation mode". If you turn an active switch off, the jeedom action "Mode Précédent" (previous mode) is run.

v1.4.1 (24&25-04-2018)
-------------

* Weather, Darksky and METAR plugins partly compatible (temperature and humidity in Home) (more information in Elgato Eve! (pressure, wind speed and direction, UV index, etc.))

* Smart compatibility under Stretch

* CO2 Generic Type with an air quality graph in Eve

* Fixed a bug when Jeedom returns "" in a numeric info command.

* Update for compatibility with Jeedom Core 3.2.x

> Warning: this update must be done AFTER updating to Jeedom Core 3.2.x so that the existing data is migrated to the Core's new generic type system.

v1.4.0 (22&23-03-2018)
-------------

* Documentation in the new format + updated by @BPhoque

* Better code to generate the QR code (in php).

* Several labels changed in the plugin configuration.

* New homebridge-specific type: "Occupancy", slightly different from "motion" in Home and Eve; it is clearer to show a presence, for example (rather than a movement).

* New homebridge-specific type: "Online", which shows the component as "No Response" in Home when its value is 0.

* New homebridge-specific type: "Push button", which is actually a switch that turns itself off. It can be linked to any action command of type "other".

* Support for the Action/Generic generic type for action commands of type "Default" only. (Like a push button).

* Support for camera commands as push buttons (Up, Down, Left, Right, Zoom in, Zoom out, Preset) and for recording as a switch.

* Better handling of the Speaker type (when there is no Mute).

* Automatic support for the TheKeys lock.

* "Outlet" and "Switch" types separated.

* Outlets in Jeedom are now real outlets in Homebridge.

* Jeedom scenarios are added as switches in Homebridge (if selected in the configuration).

* "Pressure" component changed to appear better in Eve.

* Programmable switches make their debut in HomeKit.

    * Programmable switch (Multi-value) (Homebridge):
        * A switch with one info command that contains several values depending on the type of click. ("click", "double_click", "long_click"

    * Binary programmable switch (Single click) (Homebridge):
        * A switch where the info command is binary and corresponds to a single click on the button.
    * Binary programmable switch (Double click) (Homebridge):
        * A switch where the info command is binary and corresponds to a double click on the button.
    * Binary programmable switch (Long click) (Homebridge):
        * A switch where the info command is binary and corresponds to a long click on the button.
 
* Docker compatibility (Alpha): (still no support), but some changes were made to make the plugin easier to use in the official Jeedom Docker in "Host" network mode.

* Graphs shown in the Eve app (Alpha support). Works for the following types:

    * Temperature (each data point is an average of the previous 10 minutes)
    * Humidity (each data point is an average of the previous 10 minutes)
    * Pressure (each data point is an average of the previous 10 minutes)
    * Door or Window
    * Motion
    * Electric power (each data point is an average of the previous 10 minutes)

> This is Alpha support, just because it is fun :) The graphs were developed by reverse engineering the Elgato Eve components, so there may be inconsistencies. The graph data is what was collected while the Homebridge daemon was running, so some information may be missing. The graphs are for information only. Apart from the first three types, which can be in the same device, the others cannot be combined (you have to stick to the Elgato products).

> Graphs need data to appear. If you see nothing the first time, close the Eve app completely, then open it again so that it refreshes the components.

v1.3.5 (12-12-2017)
------------------
* It is no longer necessary to select the user
* Actions no longer need to refer to the state they are linked to, except for multi-outlets or multi-relays (split)
* QR code to set up the bridge (careful: cameras and additional platforms must still scan the PIN)
* Nicer configuration page
* An error is shown if the internal address uses https
* Homebridge updated to 0.4.32 and HAP-Nodejs to 0.4.36

v1.3.4 (29-11-2017)
-------------------
* Rewrote the way thermostats work, more logical :)
* Additional accessories, to install Homebridge plugins that only publish an accessory
* Documentation update.
* Bug fixes

v1.3.3 (13-11-2017)
-------------------
* Documentation changes
* Support for the Open and Close actions for garage doors.
* DebugInfo now shows the accessory creation log (if it has not been truncated yet)

v1.3.2 (09, 10 and 12-11-2017)
---------------------
* Merged file for the documentation
* Another inversion bug fixed
* Fixed the Siri bug with "Open all the living room shutters"
* Better repair and reinstallation
* Documentation fixed

v1.3.1 (31-10-2017)
---------------
* invertBinary bug on presence without inversion
* Documentation update
* Nuki lock compatibility

v1.3 (30-10-2017)
------------------
* Plugin separated from the Mobile App plugin.
* The configuration of the Mobile App plugin is carried over if it is installed.
* Better repair and more thorough installation to avoid various problems.
* Documentation completely rewritten and adapted by @bphoque, nearly 60 A4 pages!!!
* "Info/Generic" type supported for Jeedom infos of type Numeric, Binary and Other, in the Eve app only (not available in "Home" yet).

>Do not change this type in Jeedom while Homebridge is running

* The generic types "Info/Shock", "Info/Wind (direction)", "Info/Wind (speed)", "Info/Rain (mm/h)", "Info/Rain (accumulation)", "Info/Pressure" and "Info/Sound (dB)" are handled as "Info/Generic" and shown in Eve.
* Lights: fixed for some plugins (see the forum announcement)
> If you had a Philips Hue v1 bridge, you now have access to HomeKit.
* Alarm: the modes can be linked to HomeKit's fixed modes: Away, Night, Home, Off. Works for reading AND control.
* Thermostat: (works better in Eve): the setpoint temperature works, and the modes can be linked to HomeKit's fixed modes: Heat, Cool. As the control is done in Jeedom, the auto mode is useless in HomeKit. The status is in a generic field (visible in Eve) (this makes it possible to link the modes and gain a feature instead of simply showing you that your heating is heating). The lock also appears in Eve.
* New plugin design, simpler: no need to choose the plugins to send to Homebridge any more; the choice is now made per device.
* "DebugInfo" window (with the "info" or "debug" log level) to provide important details of your configuration when you ask for help on the forum (on request).
* Invisible devices are added to Homebridge as long as "Send in Homebridge" is ticked.
* Delay on light, shutter and volume sliders; otherwise every value was sent to Jeedom. They are now sent only once the slider in Home has not moved for 500 ms.
* Official Tamper Generic Type supported (binary).
* The garage door states (Open (255), Opening (254), Stopped (253), Closing (252), Closed (0)) can be customized with other values.
* Homebridge-specific types: I can now create types specific to Homebridge. They are not part of the core (like the generic types) but complement them. However, they have to be set manually in the plugin (the generic types are still the main ones; these types are an addition for generic types that do not exist).
* New Homebridge-specific types:
    * Faulty status (binary: 0:no/ 1:yes -> can be mapped to a binary representing, for example, a dead node in Z-Wave).
    * Active status (binary: 0:no/ 1:yes -> can be mapped to the "online" status of a Xiaomi Yeelight, for example).
* Speakers: should work automatically with the Sonos plugin, for example (to be tested). The types are:
    * Info/Speaker Mute (binary)
    * Info/Speaker Volume (percentage)
    * Action/Speaker Mute
    * Action/Speaker UnMute
    * Action/Speaker Toggle Mute (either Toggle or Mute/Unmute; both choices are possible separately)
    * Action/Speaker Volume (typically a slider)

>Info/Speaker Mute is required; it is strange, but HomeKit demands it.

v1.2.1
--------
* Bugfix: Window sensors
* Bugfix: Somfy shutters
* Bugfix: Electricity consumption failing on Z-Wave components
* Bugfix: Charging state for battery-powered devices

v1.2.0
-------
* Stable release

v1.1.4
----
* Bugfix: unregister Accessories in case of an error
* Homebridge & HAP-NodeJS update
* Bugfix: Temperature isNaN -> 0
* first support for Tamper
* Bugfix: Null or Undefined values are no longer sent to HomeKit
    
v1.1.2
----
* Basic alarm support: needs a configuration in the plugin to map the NIGHT, AWAY and HOME modes to Jeedom ALARM_SET_MODE
    
v1.1.1
--------
* Bugfix: Cached values restored on restart
* Bugfix: Light sensor values kept within limits

v1.1.0
--------
* Support for Homebridge Platforms in expert mode (Cameras, other...)
* Code documentation
* Feature freeze, debugging needed before a stable version

v1.0.27
---------
* Simplified adding/removing services
* Started solving the LightBulbs problems, not finished yet

v1.0.26
----------
* Battery percentage handled through the "BATTERY" generic type
* If < 20%, a "LowBattery" flag is set in HomeKit to be shown in Home/Eve/...
* The "charging" state is set to "not chargeable" for now, because we need to see how it is handled in Jeedom

v1.0.25
--------
* Code cleanup and simplification
* Better handling of services when they change (generic types changed)

v1.0.24
----------
* Optimization (loops stop once the item is found, faster on large installations)

v1.0.23
--------
* if a shutter is 95% open, show 100% in Home (mechanical wear, recalibration)

v1.0.22
--------
* Doorbells prepared for future HomeKit support by Apple

v1.0.21
----------
* Fixed Lock handling: they work
*!!! if you use an iPad as a HomeKit home hub, remember to disable Siri so that nobody can shout "Siri, open the front door" through the letterbox (it has happened!) !!!*

v1.0.20
-------
* Clearer and more verbose logs when creating the Characteristics

v1.0.19
---------
* Support for garage doors/barriers. Use only BARRIER_STATE or GARAGE_STATE (handled the same way, states 255,254,253,252,0) and GB_TOGGLE

v1.0.18
--------
* OPENING and OPENING_WINDOW types combined, because they are the same type in Homebridge.
* Added the Model (name of the eqLogic type) and the Serial Number (object ID + logical ID) in Homebridge.

v1.0.17
--------
* The debug level of the Mobile App plugin is taken into account (save the level and restart the daemon to apply it)
* Code simplification (removed useless things such as creating an http server)

v1.0.16
--------
* debug mode added to the platform; it will be linked to the plugin's status.
* Log messages translated into French, more verbose, clearer and more detailed, to help you even better if there is a problem.
* Changed what the UUIDs are made of: only the Jeedom ID and the device name (the Jeedom room used to be included).

>This means that when you install this version, your devices in Home disappear and come back in the default room (and your scenes and automations break).

    * On the bright side: you can now move devices to another room in Jeedom without losing them in Home. Unfortunately, they will not move in Home (not implemented in Homebridge).
    * for now I kept the device name in the identifier, because renaming a device in Jeedom would break everything in Home (for now) anyway.
* Changed the long-polling delay to optimize systems with fewer state changes.
* Changed how it works. The device states are now read when the plugin starts and updated in real time at each change in Jeedom or Home. Fewer requests to the Jeedom API, shorter response times in Home.
* Added a cleanup step after the Jeedom devices are added to Homebridge: everything that was not added/changed is deleted from Homebridge (if you made a device invisible or deleted it in Jeedom, for example).
* Removed the Regenerate the configuration file button: no longer needed; when you save the configuration, the file is regenerated automatically and the daemon restarted.
* Removed the Clear cache button: no longer needed; devices are deleted individually.

>If you still have a problem with a device: untick "Send in Homebridge" | restart the daemon | tick "Send in Homebridge" | restart the daemon: it is recreated cleanly (and in Home's default room).

* Added warnings and caution messages when you get close to the fateful number of 100 accessories sent to Homebridge (HomeKit does not support more than 100 accessories).
* When the daemon starts, checks that avahi-daemon and dbus are running; if not, starts them.
* When installing the dependencies, sets avahi-daemon and dbus to enabled if they are not.
* Various fixes, simplifications and optimizations.
    

