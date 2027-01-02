---
layout: default
lang: en_US
title: Homebridge plugin
description: Homebridge plugin documentation
---

>**If you want to bring networked HomeKit devices into Jeedom, this is not the right plugin: use [#plugin-hkControl](https://nebzhb.github.io/jeedom_docs/plugins/hkControl/fr_FR/){:target="_blank" rel="noopener"} instead!!**

About Homebridge
=======================

*The Homebridge plugin* is a daemon that lets you interact with a home automation system through the Siri voice assistant on iOS. HomeKit was introduced with iOS 8 but has only been truly usable since iOS 10, thanks to the Home app.

![homekit-logo](../images/homekit-logo.jpg)

The Jeedom Homebridge plugin therefore exposes Jeedom devices, which are then seen as accessories compatible with the *HomeKit* protocol.

It can also expose them in *Matter*, the standard shared by Apple, Google, Amazon and Samsung: your Jeedom devices can then also be controlled from **Google Home**, **Amazon Alexa**, **Samsung SmartThings** or any other compatible app. See [Adding Jeedom to Matter](#adding-jeedom-to-matter).

>Homebridge is not officially supported by Apple. Apple can block this protocol at any time.

What can you do with Homebridge?
---------------------------------

![schemaHomebrdige](https://market.jeedom.com/filestore/market/plugin/images/homebridge_screenshot1.png)

Homebridge can be used with a HomeKit-compatible app (Home or Eve) or with the Siri voice assistant.

Since iOS 10, the Home app (included with iOS by default) lets you control HomeKit-compatible devices. There is also the Eve app, which displays many more generic types, as well as graphs for some of them (if the option is ticked in the plugin configuration)

![cuisine-homekit](../images/cuisine-01.png) ![cuisine-homekit](../images/salon-01.png) ![cuisine-homekit](../images/salle-de-bain-01.png)

Devices can be sorted by room. You can also add accessories to your favorites on the home page. A dedicated page shows the state of all the accessories.

![piece-homekit](../images/piece-homekit.jpg) ![piece-homekit](../images/accueil-01.png) ![etat](../images/etat.png)

Many accessories are supported.

![garage-homekit](../images/acchb.png)

Siri can interact too: it answers questions and performs actions.  

![siri-01](../images/siri-01.jpg) ![siri-02](../images/siri-02.jpg)

The plugin supports scenarios. You can run them directly from Apple's Home app.

HomeKit has the advantage of working away from home. The only condition: you need a home hub.
An Apple TV or a HomePod can act as the home hub (no longer the iPad since the new HomeKit architecture of 16.2). They must be signed in to the same iCloud account.
>For best results, use an Apple TV or a HomePod as the home hub. As they are mains-powered, they are much more reliable.

>HomeKit is the official name of the protocol developed by Apple. Homebridge is its open source equivalent, developed by nfarina, who extended the HAP-NodeJS project, the engine behind Homebridge.

Installing and enabling the Homebridge plugin
==============================================

The Homebridge plugin must be installed from the Jeedom Market.

![pluginHB](../images/pluginHB.png) ![pluginHB](../images/pluginHB2.png)

Once the plugin is installed, simply enable it by clicking "Enable".

![activationHB](../images/activationHB.png)

Installing the dependencies
----------------------------

Jeedom installs the dependencies automatically within 5 minutes. They are also reinstalled when the plugin is updated, if needed.

![installationDep](../images/installationDep.png)

*The time needed to install the dependencies depends on your hardware.*

Once the dependencies are installed, the daemon starts (within 5 minutes). If its status is not "OK", click "(re)start".

>**Jeedom in a Docker container**: the container must use *host* networking, otherwise the Home app cannot find the bridge (for Matter, a *macvlan* network with IPv6 enabled also works). If the container does not run systemd, the plugin starts and monitors Homebridge itself (as well as D-Bus and avahi): there is nothing to configure.

![demon-homebridge](../images/demon-homebridge.png)

Updating the dependencies manually
------------------------------------

To update the dependencies manually, click "Restart".

![dependances-homebridge](../images/dependances-homebridge.png)

LOG files
------------

The log files let you follow, step by step, what the process does internally and how it interacts with its environment.

These files may be needed if the plugin is not working properly.

![log](../images/log.png)

* Homebridge: records all communication with the Homebridge daemon.

* Homebridge_daemon: records what Homebridge does (for example, if an accessory is sent to Homebridge but does not appear in the Home app, this is where to look).

* Homebridge_dep: records every step of the dependency installation (worth a look if the daemon refuses to start, for example).

* Homebridge_start: contains the log of device creation in HomeKit; it can tell you why a device does not appear, or not correctly, in HomeKit

* Homebridge_historique: keeps, from one daemon start to the next, the date of what has changed and can affect Homebridge. It helps you understand why an accessory left its room or no longer works as before. It is also shown in DebugInfo, most recent first.
  * Accessories added, removed or recreated in Home, with the reason (unticked, disabled, name changed…).
  * Generic types, command settings (inversion, minimum, maximum…) and settings of the room window (garage, air quality, buttons, modes…).
  * Plugin configuration (without codes or passwords) and installed versions.
  * It is for information only: rooms and automations are stored by Apple, the plugin cannot restore them. Command values are not in it, they are in Jeedom's own history.

* DebugInfo: this is not really a log but debugging information that can help diagnose your problem. To get it, set the daemon logs to "Debug" or "Info", then refresh the window (F5). The DebugInfo icon then appears next to "Configuration" in the Homebridge plugin. Just click it.
  * At the top, a summary repeats the state of the banner of the configuration page (problems, versions, number of accessories).
  * Each category unfolds with a click and has its own copy button; the slowest ones (Avahi, Homebridge cache…) are filled in a few seconds after opening.
  * The *Filter devices* field (name or ID) keeps only the device concerned, its commands, its room and its accessory in the Homebridge cache.
  * The *Homebridge Cache* is summarized (one line per accessory); filter to see a full accessory, or use *Download* for the complete file.
  * *Copy for the forum* prepares a message to paste as is on the forum, one category per foldable block; with a filter, only the data of the filtered device is copied.
  * Passwords, tokens, keys and the PIN are masked, and the pairing codes (last section) are never copied for the forum.

![ExempleDebugInfo](../images/debugInfo.png)

Configuring the Homebridge plugin
=================================

Creating the Homebridge bridge
--------------------------

To create the Homebridge bridge, go to the "Management" section and click "Configuration".

![gestion](../images/gestion.png)

The configuration page is organized in sections: the status banner at the top, then **Pairing**, **Options**, **Tools** and **Troubleshooting** (folded; click its title to open it).

![page-configuration](../images/hb2-matter-page-configuration.png)

### Status banner

At the top of the page, the banner tells you whether Homebridge can work. Its color follows the most serious problem:

* green, *Everything is in order*;
* orange, *To be verified*;
* red, *Problem* (or *Issues* if there are several).

All the problems found are listed below, from most to least serious, with a red or orange icon. Where possible, a button fixes them directly (*Restart the daemon*, *Restart Avahi*). If the daemon is stopped, start it with the button in Jeedom's **Daemon** box, just above. Among other things, the banner checks:

* Jeedom's internal address (invalid or using https) and that Jeedom answers Homebridge (whitelisted IPs);
* that the daemon is running, is not restarting in a loop, and that Homebridge is not crashing;
* that homebridge-jeedom answers, and how quickly;
* the **number of accessories** on the bridge: HomeKit accepts 149 at most; beyond that, the bridge is rejected;
* **changes not yet applied** (options, platforms, devices, generic types, rooms, devices sent or not to Homebridge…): restart the daemon to apply them;
* that avahi and D-Bus are running: without them, the bridge is not announced on the network and the Home app cannot find it;
* errors from the last hour in the homebridge and homebridge_daemon logs, and any failure of the last dependency installation (homebridge_dep log);
* that Config-UI-X answers;
* for **Matter**: IPv6 active on Jeedom's network interface, network of the Docker container, home hubs (HomePod, Apple TV) reachable over IPv6, system time synchronized and Matter bridge started (see [The network](#the-network));
* new dependencies available, GMP, memory;
* for information: Homebridge's built-in debugging, the Config-UI-X terminal or the plugin's debug log left enabled.

Below the messages, small tags sum up the state (hover over them for details):

* the address Homebridge uses to reach Jeedom (127.0.0.1, on the same machine), the response time of homebridge-jeedom and the number of accessories on the bridge, with a gauge (green, orange when close to 149, red beyond);
* the versions of Homebridge, Config-UI-X, Node.js (the one built into Homebridge) and homebridge-jeedom, the latter in orange when a new version is available.

Mere information (debug log, active Config-UI-X terminal…) appears as blue tags to the right of the title.

The banner and the pairing state refresh by themselves every 5 seconds (every minute for the heaviest checks): after a fix, or after pairing from the iPhone, there is no need to refresh the page.

These checks also appear in Jeedom's **Health** page (*Internal Access to Jeedom*, *Accessories on the HomeKit bridge* and *Homebridge Control* rows, without the mere information) and in the debug information (plugin info page and message prepared by the *Community* button).

### Pairing

To create the bridge, just give it a name and a "PIN" code. The Matter bridge is created at the same time, with its own codes.

![homekit-non-appaire](../images/hb2-homekit-non-appaire.png)

* *Homebridge Name*: the name of the Homebridge bridge (HomeKit and Matter). It must be unique on the network.


>Changing the Homebridge name may force you to remove and re-add the bridge in the Home app (rooms, scenes and automations to redo), and likewise in your Matter apps: if the bridge is already paired, a confirmation reminds you of this when you change the name.

* The **HomeKit** block shows the *Homebridge PIN* and the *QR code* of the bridge: either can be scanned with the iPhone from the Home app (+ > Add Accessory).

* *Homebridge PIN*: lets you customize the Homebridge PIN code (XXX-XX-XXX format). There is no need to change it: it does not add any security.

* Next to the HomeKit title, a label tells you whether the bridge has already been added to the Home app: green *Paired* or gray *Not paired yet*. Once paired, a reminder appears below the PIN and the QR code: extra cameras, platforms and accessories are added with the PIN, not with the QR code.

![homekit-appaire](../images/hb2-homekit-appaire.png)

* The **Matter** block, next to it, shows the *Manual pairing code* and the *QR code* of the Matter bridge, for use in Google Home, Amazon Alexa, Samsung SmartThings… These codes are created by Homebridge and cannot be changed. The label shows whether the bridge is already paired and with how many controllers, and tags below the codes show which ones. See [Adding Jeedom to Matter](#adding-jeedom-to-matter).

![matter-appaire](../images/hb2-matter-appaire.png)


>For HomeKit, Apple does not accept the following PINs: 000-00-000, 111-11-111 -> 999-99-999, 123-45-678, 876-54-321. If you change it, the HomeKit apps will have to be set up again.

### Options

* *Homebridge Interface(s)*: shown if Jeedom has several network interfaces (or if an interface has already been ticked), one per line with its IP address: the interface(s) Homebridge listens on. If you select none, Homebridge decides for you. If you select several, beware of loops. A ticked interface that no longer exists is shown in red (*missing*) so that you can untick it.

* *Send new Jeedom devices to Homebridge by default*: if you untick this box, any new device added to Jeedom is not added to Homebridge at the next daemon restart. You will have to tick the box in front of the device name manually (see the next chapter). Ticked by default, to match the previous behavior.

* *Enable Graphs in Eve*: records data so that it can be shown as graphs in Eve. (No support) Works for: temperature, humidity, pressure, brightness, air quality, motion, door/window, light, switch, scenario, power and thermostat. A device with several sensors shows all its graphs. The graphs were developed by reverse engineering the Elgato Eve components, so there may be inconsistencies. The graph data is what was collected while the Homebridge daemon was running, so some information may be missing. The graphs are for information only.

* *Enable built-in debugging for Homebridge and its plugins*: very verbose, only enable it for troubleshooting. Turns on the full debug mode of Homebridge and the other plugins (Homebridge's DEBUG=* mode; the daemon must be restarted). It is separate from the plugin's log level so that the log stays readable, even in debug.

* *View Matter internal logs*: adds the internal messages of Homebridge's Matter engine to the homebridge_daemon log (`[Matter/...]` lines). Very verbose, only enable it for troubleshooting. When unticked, only its errors are shown. The daemon must be restarted.

* *Enable Terminal in Config-UI-X*: gives access to a terminal (shell) from the Config-UI-X interface. Security risk: only tick it if you need it.

### Tools

* *Open Config-UI-X*: opens the homebridge-config-ui-x interface (pre-installed and configured) in a new tab, after a message reminding you what is kept or not. Changes made in this interface are applied at the next Homebridge restart, except for:
  * the Homebridge bridge (name, PIN, Matter…): change it on the plugin's configuration page;
  * the homebridge-jeedom plugin, managed by the Jeedom plugin;
  * the Config-UI-X plugin itself;
  * updating Homebridge, which is strongly discouraged (it installs a second Homebridge on your system): reinstall the plugin's dependencies instead; they will put everything back in order if you did it anyway;
  * if you use the hkControl plugin, the bridges of the devices exposed through Homebridge (HkControl platform): they are recreated at each restart; change them in hkControl (*Exposer via Homebridge*).

  Config-UI-X can only be reached from your local network (port 33221). If the interface does not show up, try http://yourIP:33221/

> **IMPORTANT**: the Config-UI-X interface always asks you to log in (the option to disable authentication has been removed: this interface can be reached from your whole network and can modify Homebridge). If you have never logged in, the defaults are: user admin and password admin. **Change this password** in Config-UI-X, three-dot menu at the top right > User Accounts. If you had already logged in before, your cookie stays valid until you log out.

* *Plugins for Homebridge*: installs and manages other Homebridge plugins (npm modules named homebridge-xxx). Read the documentation of each plugin before adding it. The window shows the Node.js and Homebridge versions in use, then:
  * *Install a plugin*: type its name (`xxx`, `homebridge-xxx` or `@author/homebridge-xxx`), then *Search*. A card shows its latest version, its description, links to its npm page and its GitHub, and whether it says it is compatible with your Node.js and your Homebridge. Then click *Install*;
  * *Installed plugins*: one card per plugin, with its version, npm / GitHub links, description and the *Uninstall* button. Updates are checked automatically on opening ("checking…" next to the version; npm is slow): the edge of the card turns green if the plugin is up to date, orange if a new version exists, and the *Update* button only appears in that case. *Check for updates* runs the check again;
  * *Configure* (on plugins that offer a form, which is most of them): opens the Plugins page of Config-UI-X, where the plugin is configured with a form, simpler than pasting JSON (local network only). After installing such a plugin, the window offers to open Config-UI-X directly; once the plugin is configured, restart the daemon. Pasting its configuration into *Platforms and Accessories* is still possible;
  * during an installation, update or removal, a box saying "Installation of …" is shown: do not close the window, it can take several minutes;
  * on removal, if an extra platform or accessory uses this plugin, the confirmation says so and offers to delete its configuration as well (without its plugin, Homebridge ignores it or refuses to start);
  * at the bottom, in small print: the plugins managed by the Jeedom plugin (homebridge-jeedom, Config-UI-X…), updated along with the dependencies.

  After an installation or a removal, the window offers to restart the daemon.

* *Platforms and Accessories*: opens a window with two tabs, *Platforms* and *Accessories*. Each configuration (given in the documentation of its plugin: homebridge-camera-ffmpeg or homebridge-nest for a platform, homebridge-freemote for an accessory, for example) is in its own block:
  * the block title shows its name, with the plugin that handles it when recognized ("likely" if it is only guessed from the name);
  * each block is checked as you type: invalid JSON, a whole `"platforms"` array pasted instead of the object it contains, a platform pasted into the Accessories tab (or the other way round)…;
  * *Format* re-indents the JSON, the arrow folds or unfolds the block, the trash can deletes it;
  * *Add a platform* (or *an accessory*) creates a new empty block;
  * if the plugin offers a form, the block's *Configure in Config-UI-X* button opens it: this is often simpler. What you save in Config-UI-X shows up here when the daemon restarts.

  *Save* saves both tabs (not possible while a block has an error), then offers to restart the daemon.

>These two tools are advanced, unsupported features: a confirmation is requested before opening them.

* *Import Cameras* (only shown if one of these plugins is installed): automatically imports the cameras into the extra platforms (BETA, to be checked):
  * *From the Camera plugin*: the camera's "Stream URL" field must be filled in;
  * *From the Hikvision plugin*;
  * *From Synology Surveillance Station*.

>The import may create a duplicate if you had already added your camera before; once imported, a camera is no longer modified by this import (thanks to the "serialNumber").

>For experienced users only. There is no support for these extra plugin configurations and imports.

### Troubleshooting

The repair buttons are not visible right away: the section is folded at the bottom of the page; **click *Troubleshooting* to unfold it** and show the buttons (see the bottom of the screenshot of the configuration page, at the beginning of this chapter).

* *Repair*: recreates the HomeKit bridge: new identifier, new name ("Jeedom Repaired xx"), accessory cache erased. The PIN does not change. The Matter bridge is recreated too, with a new QR code. A confirmation explains what will happen.


>First remove the bridge from the Home app (Home Settings > Bridges), and the Matter bridge from each app it was added to. After the repair, add it again (QR code or PIN) and put your accessories back in their rooms: the HomeKit scenes and automations that used them have to be redone.

>**Keep the new bridge name** given by the repair; do not put the old name back in *Homebridge Name*. On the network, the bridge announces itself by its name (Bonjour/mDNS) and the iPhone remembers that announcement for a while. If the new bridge takes the old name, the Home app may confuse it with the old one: adding it fails or the bridge cannot be found. A new name forces all devices to take the new announcement. You can then safely rename the bridge in the Home app: it changes nothing on the network.

* *Repair & Reinstall*: repairs like *Repair* (new identifier, new name to keep, cache deleted), then completely reinstalls Homebridge and its dependencies.

>Only do this when advised by a forum member, and remove the bridge from the "Home" app.

* *Reinstall*: completely reinstalls Homebridge WITHOUT touching the bridge (identifiers and cache kept).

>Only do this when advised by a forum member

* *Repair Matter*: recreates only the Matter bridge (Matter cache erased, new QR code). The HomeKit bridge is not affected. The daemon restarts within 5 minutes, or restart it manually.

>First remove the Matter bridge from each app it was added to (Google Home, Alexa, Home…) and, on iPhone, in Settings > General > Matter Accessories. Then add it again with the new QR code.


Once the *Homebridge Name* and *Homebridge PIN* fields are filled in correctly, finish the configuration by clicking **Save**. The daemon restarts.


>A QR code is generated automatically. It makes adding the Jeedom bridge to HomeKit easier. See the "Adding Jeedom to HomeKit" section.

Adding accessories and scenarios to Homebridge
------------------------------------

Devices have to be added manually: click a room on the plugin page.

For each room, the page shows the number of devices and scenarios **sent** to Homebridge, not the total number in the room. Anything disabled in Jeedom is not sent, so it is not counted. A disabled room is greyed out and sends nothing, neither devices nor scenarios. The filters above the rooms show only those to check, enabled or disabled.

The badges of a room show how many devices are concerned at the last daemon startup: in **red** those with errors, in **orange** those to check. The details are in the room. While the daemon is starting, the message "Daemon starting…" is shown next to the title and the badges appear at the end.

The button to the right of the search switches to the list view: one line per room, with the same information in columns.

At the top of the window, the **Room sent to Homebridge** switch must be on. Next to it, a summary gives the number of devices, those sent to Homebridge, those with warnings and those without a generic type. The search field (device name, nickname or command name) and the filter (*All*, *Sent*, *Not sent*, *With alerts*, *No generic type*) help you find your way around a large room.

Each device has its own card. Folded, it shows the essentials:

* the **Send to Homebridge** switch (applies to HomeKit and Matter);
* the families of the chosen generic types (Light, Shutter, Outlet…) and the number of commands that have a generic type;
* Homebridge's warnings from the last daemon start, for example « Pas de type générique "Info/Lumière Etat" » (these messages are in French: here, the Info/Light State generic type is missing): the card then turns orange (red if there is an error). Hover over the warnings badge to see the date of that start. If you have changed the device since then, restart the daemon to check that the warning is gone.

The edge of the card is green if the device is sent, orange if it has warnings, red if it has an error, gray if it has no generic type, and blue if it is handled by hkControl or comes from reverseHomebridge. As long as a card has unsaved changes, its whole frame is orange. The families, the number of commands with a type and the *Not sent* label follow your choices without waiting for you to save.

The card's **⋮** menu lets you **rename the device in Home** (nickname: the name becomes editable directly in the card header, Enter to confirm, Escape to cancel; you can also click the nickname shown next to the name), open the device in Jeedom or copy its debug information. If the device is already in Home under its old name, it is deleted there and created again: it will appear in the room where the bridge is. The same happens if the device is renamed in Jeedom while it has no nickname. In that case, the banner at the top of the plugin configuration says so before the daemon restarts (just enter the old name as the nickname to keep the accessory as it is), and the creation log mentions it at startup.

Scenarios are at the bottom of the window, each with its own switch. They become switches in Home: turning one on starts the scenario; turning it off stops it (if it was still running). The switch stays on as long as the scenario is running. Each scenario counts as one accessory (149 at most per bridge). In Matter, they appear as outlets.

The **Save** button is always visible at the bottom of the window, with the number of pending changes. If you close the window with unsaved changes, a confirmation reminds you. After saving, the **Restart the daemon** button applies your changes: the window reloads by itself once Homebridge has started, with the warnings from this new start.

>If you made changes, such as changing a generic type, editing a setting or adding an accessory, you must restart the daemon for Homebridge to take them into account.

Configuring the generic types
=================================

General information
----------

When you click a device's card, its commands appear with their current value and their generic type, which is used for communication between your Jeedom and Homebridge. For an action command linked to a state (the action's *Value* field in Jeedom), the value column shows the name of that state, preceded by a small chain.

Under **Suggestions**, the generic type menu offers the types that match the command (info or action, binary, numeric…) in the families already chosen on the device, each labeled with its family. Then come all the types sorted by family, the device's own first; in each family, the ones that match the command are at the top and the others are grayed out (but can still be chosen). Type a few letters to search for a type. Types specific to Homebridge carry the *Homebridge* label.

If an action command is linked to its state (the action's *Value* field in Jeedom) and their generic types are not from the same family (a *Switch* action on an *Outlet* state, for example), a tip appears below the table. Each action is only compared with its own state: a multiple relay with a light and an outlet is still consistent.

If a device has several *Switch State* commands, each *Switch Button On/Off* action must have its state in its *Value* field: this is how Homebridge knows which switch it controls (the order of the commands does not matter). An action without a linked state shows "No linked state" in orange, and a tip reminds you of it below the table.

Some generic types have extra settings (alarm or thermostat modes, states of a gate or garage, air quality thresholds, buttons of a programmable switch, adaptive lighting): they appear below the table as soon as the type concerned is chosen.

Most generic types are already filled in. In some cases, a manual configuration is needed (for the Virtual plugin, or if the plugin's developer did not fill them in).

Here are the available generic types:

Light
----------

|Generic type  | Required | Possible values |
|---------------|:---------:|-------------|
|Info/Light State|`YES`|Binary<br/>0 = Off<br/>1 = On<br/>or, if a single command gives both the state and the brightness, the brightness:<br/>0-100 or 0-99 or 0-255<br/>(depending on the max of Action/Light Slider)<br/>0 = Off<br/>other than 0 = On|
|Info/Light Luminosity|`NO`|Brightness<br/>0-100 or 0-99 or 0-255<br/>(depending on the max of Action/Light Slider)<br/>With Info/Light State on the binary command|
|Action/Light Slider|`If dimmable`|Ref. to Info/Light Luminosity<br/>(or Info/Light State if a single command gives both the state and the brightness)|
|Action/Light Button On|`YES`|Ref. to Info/Light State|
|Action/Light Button Off|`YES`|Ref. to Info/Light State|
|Info/Light Color|`NO`|#RRGGBB format|
|Action/Light Color|`If Info/Light Color`|Ref. to Info/Light Color|
|Info/Light Temperature Color|`NO`|Mired (<=500) or Kelvin (>500)|
|Action/Light Temperature Color|`If Info/Light Temperature Color`|Ref. to<br/>- Info/Light Temperature Color<br/>Min & max required|
|Action/Light Toggle|`NOT used`|N/A|
|Action/Light Mode|`NOT used`|N/A|

`(See the examples in 9.1 for an explanation)`

Outlets
----------

|Generic type  | Required | Possible values |
|----------------|:-----------:|------------|
|Info/Outlet State|`YES`|0 = Off<br/>1 = On|
|Action/Outlet Button On|`YES`|Ref. to Info/Outlet State|
|Action/Outlet Button Off|`YES`|Ref. to Info/Outlet State|
|Info/Outlet In Use|`NO`|0 = Not in use<br/>1 = In use<br/>If absent: deduced from Info/Electric power (> 1 W)|
|Action/Outlet Slider|`NOT used`|N/A|

Fan
----------

|Generic type  | Required | Possible values |
|----------------|:-----------:|------------|
|Info/Fan State|`YES`|0 = Off<br/>1 = On<br/>or a percentage if it has a speed|
|Action/Fan Button On|`YES`|Ref. to Info/Fan State|
|Action/Fan Button Off|`YES`|Ref. to Info/Fan State|
|Action/Fan Rotation Speed|`NO`|0-100<br/>Ref. to Info/Fan State|

Valves
----------

|Generic type  | Required | Possible values |
|----------------|:-----------:|------------|
|Info/Tap State|`YES`|0 = Off<br/>1 = On|
|Action/Tap Button On|`YES`|Ref. to Info/Tap State|
|Action/Tap Button Off|`YES`|Ref. to Info/Tap State|

|Generic type  | Required | Possible values |
|----------------|:-----------:|------------|
|Info/Irrigation State|`YES`|0 = Off<br/>1 = On|
|Action/Irrigation Button On|`YES`|Ref. to Info/Irrigation State|
|Action/Irrigation Button Off|`YES`|Ref. to Info/Irrigation State|

|Generic type  | Required | Possible values |
|----------------|:-----------:|------------|
|Info/Generic valve State|`YES`|0 = Off<br/>1 = On|
|Action/Generic valve Button On|`YES`|Ref. to Info/Generic valve State|
|Action/Generic valve Button Off|`YES`|Ref. to Info/Generic valve State|
|Action/Generic valve Duration|`NO`|0-3600 seconds|
|Info/Generic valve Remaining Duration|`NO`|0-3600 seconds|

Switches
----------

|Generic type  | Required | Possible values |
|----------------|:-----------:|------------|
|Info/Switch State|`YES`|0 = Off<br/>1 = On|
|Action/Switch Button On|`YES`|Ref. to Info/Switch State|
|Action/Switch Button Off|`YES`|Ref. to Info/Switch State|

Push button
----------

|Generic type  | Required | Possible values |
|----------------|:-----------:|------------|
|Action/Push Button|`NO`|type = "Default" in Jeedom|

Shutters
--------

|Generic type  | Required | Possible values |
|---------------|:----------------:|----------------|
|Info/Shutter state|`NO, but only one state`|If binary:<br/>0 = Closed<br/>1 = Open<br/>If inverted binary:<br/>1 = Closed<br/>0 = Open<br/>If numeric:<br/>min of the slider (0 otherwise) = Closed <br/>max of the slider (100 otherwise) = Open|
|Info/Shutter State Closing|`NO, but only one state`|If binary:<br/>1 = Closed<br/>0 = Open<br/>If inverted binary:<br/>0 = Closed<br/>1 = Open<br/>If numeric:<br/>min of the slider (0 otherwise) = Open<br/>max of the slider (100 otherwise) = Closed|
|Action/Shutter Button Up|`If Down`|If no state -> switch<br/>If state: ref. to Info/Shutter state|
|Action/Shutter Button Down|`If Up`|If no state -> switch<br/>If state: ref. to Info/Shutter state|
|Action/Shutter Button Stop|`NO`|If no state -> switch<br/>If state: stop button, only used in Matter|
|Action/Shutter Button Slider|`If used alone`|Ref. to Info/Shutter state|
|Info/Shutter State Horizontal Tilt|`NO`|Angle 0->90°|
|Action/Shutter Slider Horizontal Tilt|`If H tilt state`|Angle 0->90°<br/>can be changed with the slider's min-max|
|Info/Shutter State Vertical Tilt|`NO`|Angle 0->90°|
|Action/Shutter Slider Vertical Tilt|`If V tilt state`|Angle 0->90°<br/>can be changed with the slider's min-max|

Venetian blinds (BSO)
----------

Not supported yet (but possible with normal Shutters and the tilts)

Motorized windows
-------------------

|Generic type  | Required | Possible values |
|---------------|:----------------:|----------------|
|Info/Motorized Window State|`YES`|0 = Closed<br/>100 = Open|
|Action/Motorized Window UP|`If Down`|Ref. to Info/Motorized Window State|
|Action/Motorized Window DOWN|`If Up`|Ref. to Info/Motorized Window State|
|Action/Motorized Window Slider|`If used alone`|Ref. to Info/Motorized Window State|

Pilot wire heating
---------------------

Use the Thermostat plugin.

Locks
--------

|Generic type  | Required | Possible values |
|---------------|:----------------:|----------------|
|Info/Door lock State|`YES`|0 = Unsecured (unlocked)<br/>1 = Secured (locked)|
|Action/Door lock Button Open|`YES`|Ref. to Info/Door lock State|
|Action/Door lock Button Close|`NO`|Ref. to Info/Door lock State|

Alarm
------

|Generic type  | Required | Possible values |
|---------------|:----------------:|----------------|
|Info/Alarm State|`YES`|1 = Triggered<br/>(takes priority over active state and modes)|
|Info/Alarm State Active|`YES`|0 = Disarmed<br/>(takes priority over modes)|
|Info/Alarm Mode|`YES if linked to a HomeKit mode`<br/>`NO otherwise`|Exactly the name of an Action/Alarm Mode<br/> to be linked to Night, Home or Away|
|Action/Alarm State Armed|`YES`|Arms the alarm|
|Action/Alarm Free|`YES`|Disarms the alarm|
|Action/Alarm Mode|`NO`|Mode to be linked to a HomeKit mode (max 3)|

Sirens
-------

|Generic type  | Required | Possible values |
|---------------|:----------------:|----------------|
|Info/Siren State|`YES`|Not 1 = Not ringing<br/>1 = Ringing|

Doorbell
-------

|Generic type  | Required | Possible values |
|---------------|:----------------:|----------------|
|Info/Doorbell State|`YES`|Not 1 = Not ringing<br/>1 = Ringing|

> The doorbell appears as "Not Supported" in Home; this is normal. If you have HomePods, they ring when it is triggered. If you have several, you can choose which ones ring in the Home app, on the HomePod: "Doorbell Chime", or in "Home Settings" > "Cameras & Doorbells" > "Doorbell" > "Doorbell Chime".

> In Matter, the doorbell is a single-press button that can be used in automations.

Thermostats
-------------

|Generic type  | Required | Possible values |
|---------------|:----------------:|----------------|
|Info/Thermostat Status (BINARY)|`NO`|0 = Off<br/>1 = Running (heating or cooling depending on the mode)<br/>Only used without the (HUMAN) state|
|Info/Thermostat Status (HUMAN)|`NO`|'heat' or 'chauffage'<br/>'cool' or 'climatisation'<br/>any other value ('off', 'arrêté'…) = off<br/>Without the (HUMAN) or (BINARY) state, the displayed state is deduced from the mode|
|Info/Thermostat Mode|`YES if linked to a HomeKit mode`|'Off' or 'Arret' = OFF<br/>'Aucun' or 'Thermostat' = AUTO<br/>Exactly the name of an Action/Thermostat Mode<br/> to be linked to HEAT or COOL|
|Action/Thermostat Mode|`NO`|Mode to be linked to a HomeKit mode: Heat, Cool, Off and Auto (see the mode customization in the device configuration)|
|Info/Outside Temperature Thermostat|`NOT used`|N/A|
|Info/Thermostat Room temperature|`NO`|-50 → 100|
|Info/Thermostat Order|`YES`|10 → 38|
|Action/Thermostat Order|`YES`|10 → 38<br/>(or the min/max of the action command if they are set)|
|Info/Lock Thermostat|`NO`|0 = Not locked<br/>1 = Locked|
|Action/Lock Thermostat|`YES if Info/Lock`|N/A|
|Action/Unlock thermostat|`YES if Info/Lock`|N/A|

HC Thermostats
-------------

|Generic type  | Required | Possible values |
|---------------|:----------------:|----------------|
|Info/Thermostat HC State (BINARY)|`NO`|0 = Off<br/>1 = On<br/>Without it, the On / Off state is deduced from the mode (Off or not)|
|Info/Thermostat HC State (HUMAN)|`NO`|'heat' or 'chauffage'<br/>'cool' or 'climatisation'<br/>any other value = idle<br/>Without it, the displayed state (heating / cooling) is deduced from the mode|
|Info/Thermostat HC Mode|`YES if linked to a HomeKit mode`|'Aucun' or 'Thermostat' = AUTO<br/>Exactly the name of an Action/Thermostat HC Mode<br/> to be linked to HEAT or COOL|
|Action/Thermostat HC Mode|`NO`|Mode to be linked to a HomeKit mode: Heat, Cool, Off and Auto (see the mode customization in the device configuration)|
|Info/Thermostat HC ambient Temperature|`NO`|-50 → 100|
|Info/Thermostat HC setpoint Hot|`YES`|10 → 38|
|Info/Thermostat HC setpoint Cold|`YES`|10 → 38|
|Action/Thermostat HC setpoint Hot|`YES`|10 → 38<br/>(or the min/max of the action command if they are set)|
|Action/Thermostat HC setpoint Cold|`YES`|10 → 38<br/>(or the min/max of the action command if they are set)|
|Info/Thermostat HC Lock|`NO`|0 = Not locked<br/>1 = Locked|
|Action/Thermostat HC Lock|`YES if Info/Lock`|N/A|
|Action/Thermostat HC Unlock|`YES if Info/Lock`|N/A|

Gates or garages
--------------------

|Generic type  | Required | Possible values |
|---------------|:----------------:|----------------|
|Info/Portal (opening) State<br/>Info/Garage (opening) State<br/>(handled the same way)|`YES`|0 = Closed<br/>252 = Closing<br/>253 = Stopped<br/>254 = Opening<br/>255 = Open<br/>(can be set as a number or a string)|
|Action/Portal or Garage Button Toggle|`If used alone`|Ref. to Info/Portal (opening) State<br/>or<br/>Ref. to Info/Garage (opening) State|
|Action/Portal or Garage Button Open|`If no Toggle`|Ref. to Info/Portal (opening) State<br/>or<br/>Ref. to Info/Garage (opening) State|
|Action/Portal or Garage Button Close|`If no Toggle`|Ref. to Info/Portal (opening) State<br/>or<br/>Ref. to Info/Garage (opening) State|

With the toggle button, the pulse is not sent if the gate or garage is already in the requested state (open or opening for "Open", closed or closing for "Close"), according to Info/Portal (opening) State or Info/Garage (opening) State. This is useful for group commands such as "Hey Siri, close all the gates": a gate that is already closed no longer opens. If it is stopped or in an unknown state, the pulse is sent as before.

Speakers (Eve and Matter)
-----------------------------

|Generic type  | Required | Possible values |
|---------------|:----------------:|----------------|
|Info/Speaker Mute|`NO`|1 = Muted<br/>0 = Sound on|
|Action/Speaker Mute|`If no Toggle`|Ref. to Info/Speaker Mute|
|Action/Speaker UnMute|`If no Toggle`|Ref. to Info/Speaker Mute|
|Action/Speaker Toggle Mute|`If used alone`|Ref. to Info/Speaker Mute|
|Info/Speaker Volume|`YES`|%|
|Action/Speaker Volume|`YES`|Ref. to Info/Speaker Volume|

Multimedia (Eve and Matter)
-----------------------------

|Generic type  | Required | Possible values |
|---------------|:----------------:|----------------|
|Info/Volume|`YES`|Same as Info/Speaker Volume|
|Action/Volume|`YES`|Ref. to Info/Volume<br/>Same as Action/Speaker Volume|

Multi-value programmable switch
--------

|Generic type  | Required | Possible values |
|---------------|:----------------:|----------------|
|Info/Programmable Switch (Multi-Value)|`NO`|Matching values<br/>(one column per button)<br/>Separate with ;|

Binary programmable switches
--------

|Generic type  | Required | Possible values |
|---------------|:----------------:|----------------|
|Info/Programmable switch "binary"<br/>(Double click)|`NO`|Button number<br/>for grouping|
|Info/Programmable switch "binary"<br/>(Long click)|`NO`|Button number<br/>for grouping|
|Info/Programmable switch "binary"<br/>(Single click)|`NO`|Button number<br/>for grouping|

Generic/Environment/Weather
-------------

|Generic type  | Required | Possible values |
|---------------|:----------------:|----------------|
|Info/Presence Occupation|`NO`|0 = Nobody<br/>1 = Somebody|
|Info/Air Quality (AQI)|`NO`|AQI index|
|Info/Air Quality (Custom Index)|`NO`|ppb or µg/m3<br/>The thresholds (Excellent, Good, Fair, Inferior, Poor) are set below the device's commands. The command can be numeric or a text containing a number (as MQTTDiscovery sometimes creates)|
|Info/Air quality (PM2.5)|`NO`|µg/m3 (0 → 1000)<br/>With Info/Air Quality (AQI) on the device: displayed along with the index<br/>Without an index: air quality is calculated from PM2.5 using the European index (EAQI), with fixed thresholds of 5, 15, 50 and 90 µg/m3 (from Excellent to Poor)|
|Info/CO Alarm|`NO`|0 = Normal CO<br/>1 = Abnormal CO<br/>(binary commands that had the CO type were switched to CO Alarm when the plugin was updated)|
|Info/CO (ppm)|`NO`|CO level in ppm (0 → 100 in HomeKit)<br/>Without Info/CO Alarm on the device: alarm from 50 ppm|
|Info/Brightness|`NO`|0 → 100000 lux|
|Info/Presence|`NO`|0 = No motion<br/>1 = Motion|
|Info/Humidity|`NO`|%|
|Info/CO2 (ppm)|`NO`|PPM|
|Info/Weather UV Index|`NO`|Generic (Eve only)|
|Info/UV|`NO`|UV index (Eve only)|
|Info/Weather Rain|`NO`|0 = No rain<br/>1 = Rain<br/>(Eve only)|
|Info/Weather Snow|`NO`|0 = No snow<br/>1 = Snow<br/>(Eve only)|
|Info/Weather Visibility|`NO`|Generic (Eve only)|
|Info/Electric power|`NO`|Watts (Eve and Matter), negative value accepted (solar feed-in)<br/><br/>*to be added to an existing device*<br/>*Not as the only command of a device*|
|Info/Power consumption|`NO`|kWh (Eve and Matter)<br/><br/>*to be added to an existing device*<br/>*Not as the only command of a device*|
|Info/Electricity Production|`NO`|kWh (Matter only)<br/><br/>*to be added to an existing device*<br/>*Not as the only command of a device*|
|Info/Temperature|`NO`|-270 → 100 °C (HomeKit limits)|
|Info/Battery|`NO`|%|
|Info/Battery charging|`NO`|0 = NO<br/>Not 0 = YES<br/>Not present = Not rechargeable|
|Info/Smoke detection|`NO`|0 = No smoke<br/>1 = Smoke detected|
|Info/Flood<br/>Info/Water leak|`NO`|0 = No leak detected<br/>1 = Leak detected|
|Info/Door<br/>Info/Window<br/>(handled the same way)|`NO`|**If not inverted:**<br/>0 = No contact (open)<br/>1 = Contact (closed)<br/>**If inverted:**<br/>0 = Contact (closed)<br/>1 = No contact (open)|
|Info/Sabotage|`NO`|**If not inverted:**<br/>1 = No tampering<br/>0 = Tampering<br/>**If inverted:**<br/>0 = No tampering<br/>1 = Tampering<br/><br/>*to be added to an existing device*<br/>*Not as the only command of a device*|
|Info/Shock|`NO`|Generic (Eve only)|
|Info/Pressure|`NO`|Generic (Eve only)|
|Info/Sound (dB)|`NO`|Generic (Eve only)|
|Info/Rain (mm/h)|`NO`|Generic (Eve only)|
|Info/Rain (accumulation)|`NO`|Generic (Eve only)|
|Info/Wind (Direction)|`NO`|Generic (Eve only)|
|Info/Wind (speed)|`NO`|Generic (Eve only)|
|Info/Generic|`NO`|Value < 64 characters<br/>with or without a unit<br/>(Eve only)|
|Action/Generic|`NO`|"Default" type<br/>only<br/><br/>Like a push button|

Device statuses
----------
These generic types are added to a device; they cannot be alone in a device.

|Generic type  | Required | Possible values |
|---------------|:----------------:|----------------|
|Info/State Active|`NO`|0 = inactive<br/>1 = active|
|Info/Online Connectivity|`NO`|0 = offline<br/>1 = online|
|Info/State Defect|`NO`|0 = no<br/>1 = yes|

*Configuration examples are available at the end of the documentation*

To confirm, go to the plugin configuration and restart the Homebridge daemon by clicking "(re)start".

![demon-homebridge](../images/demon-homebridge.png)

Adding Jeedom to HomeKit
===========================

There are several HomeKit-compatible apps on the App Store. This documentation uses Apple's "Home" app.

![app-domicile](../images/app-domicile.jpg)

The bridge can be added manually, by entering or scanning the PIN code and selecting the bridge, or automatically by scanning the QR code.

Adding the bridge with the QR code
-------------------------

To add the bridge to HomeKit, simply scan the QR code of the **HomeKit** block with the "Camera" app. A notification appears at the top of the screen. Tap it and the bridge is added to HomeKit automatically.

![qr-code](../images/qr-code.png)
![qr-code1](../images/qr-code1.png)
![qr-code21](../images/qr-code21.png)

>As explained earlier in the documentation, Homebridge is not officially recognized by Apple. A message says that the accessory is not certified; confirm by tapping "Add Anyway".

The bridge is now part of HomeKit.

Adding the bridge manually
-------------------

To add Jeedom to HomeKit, open the "Home" app and tap "Add Accessory".

![home-1](../images/home-1.jpg)


>In this example, the home is called "Test". You can change its name in the app's settings.

Scan the PIN code and select the bridge to add. The Jeedom bridge is then added to HomeKit

![home-2](../images/home-2.jpg)
![home-3](../images/home-3.jpg)
![home-4](../images/home-4.png)


>You can also enter the PIN code manually by tapping "Don't have a code or can't scan?"

>Additional platforms and accessories must be added manually (not with the QR code)

>The Jeedom bridge cannot be added on several iOS devices. To use Homebridge on several iOS devices, simply share the home as follows:

![partage](../images/partage.png)

Organizing the accessories in HomeKit
====================================

Accessories must be properly organized in HomeKit. You need to create rooms to put them in.


>Jeedom's rooms are not imported into Homebridge. This is not due to Jeedom but to the way Apple handles rooms.

The first accessory to "put away" is the Jeedom bridge. Select the room it will go in. If the room does not exist, create it by tapping "Create", then enter the name of the new room. You can also give it its own wallpaper. To finish creating the room, tap "Save".

![home-5](../images/home-5.jpg)
![home-05](../images/home-05.jpg)
![home-051](../images/home-051.jpg)

Now all you have to do is put all the accessories in their rooms.

![home-052](../images/home-052.jpg)


>The "Include in Favorites" option shows the accessory on the app's main page

![home-053](../images/home-053.jpg)

**Accessories have to be "put away" one by one. If there are many, this part takes time**.

The full documentation of Apple's "Home" app is available at: [https://support.apple.com/en-us/HT204893](https://support.apple.com/en-us/HT204893){:target="_blank" rel="noopener"}.

Adding Jeedom to Matter
===========================

Matter is a smart home standard shared by Apple, Google, Amazon, Samsung and others. In addition to the HomeKit bridge, the plugin creates a **Matter bridge** containing your Jeedom devices: you can control them from Google Home, Amazon Alexa, Samsung SmartThings, Home Assistant or any other Matter-compatible app. Everything goes through your local network.

>Homebridge is not Matter certified. When you add the bridge, the apps warn that the accessory is not certified: this is normal.

HomeKit or Matter?
-------------------

* **In the Home app (iPhone, iPad, Mac), keep HomeKit**: it shows more types of devices (alarm, garages, gates, valves, cameras…).
* **For Google Home, Amazon Alexa, Samsung SmartThings and the others, use Matter.**

Both bridges work at the same time, with the same devices.

>Do not add both bridges to the Home app: each device would appear twice.

What you need
-------------

* **Up-to-date dependencies**: Homebridge 2.5.1 or later. The version is shown in the status banner.
* **IPv6 on your local network**: see *The network*, just below.
* **A Matter hub**, of the same brand as the app:

|App|Home hub|
|---------------|----------------|
|Apple Home|HomePod, HomePod mini or Apple TV 4K<br/>Since iOS 18, the bridge can be added without a home hub, but you need one to control your home when you are away|
|Google Home|Google device acting as a Matter hub: Nest speaker or display, Google TV Streamer…|
|Amazon Alexa|Matter-compatible Echo|
|Samsung SmartThings|Matter-compatible SmartThings hub|

>Thread is not needed: it only concerns small wireless devices, not the Jeedom bridge.

The network
---------

Matter only works over **IPv6**, on your local network. You do not need an IPv6 Internet connection: the local address each device gives itself (it starts with `fe80::`) is enough.

* Jeedom, the hubs and the phone must be on the **same network**. VLANs, guest networks and routing between networks are **not supported**.
* On your internet box or router: IPv6 enabled on the local network, Wi-Fi isolation disabled, multicast (mDNS) not filtered.
* If a firewall runs on Jeedom, let mDNS (UDP port 5353) and Matter (UDP port 5540; if it was already taken, the *homebridge* log gives the port used) through.
* **Jeedom in a Docker container**: *host* networking, or *macvlan* with IPv6 enabled. Matter cannot work with *bridge* networking.

The status banner of the configuration page checks these points and tells you what to do:

|Banner message|What to do|
|---------------|----------------|
|IPv6 is disabled or there is no fe80:: address|Enable IPv6 on the network interface shown. If it was turned off when Jeedom was installed (an option in some Proxmox scripts), the banner gives the command to copy and run|
|Docker in "bridge" networking|Switch the container to *host* networking (or *macvlan*, with IPv6 enabled)|
|Your home hubs answer over IPv4 but not over IPv6|Your HomePods or Apple TVs are there, but your network blocks IPv6 between them and Jeedom: check the router (local IPv6, Wi-Fi isolation, multicast), the Jeedom firewall, and that everything is on the same network|
|The system time is not synchronized|Set the time on Jeedom (NTP): with a wrong time, pairing may fail|
|The Matter bridge did not start|Look at the errors in the *homebridge_daemon* log, then restart the daemon|

Adding the bridge
---------------

The codes are in the plugin configuration, *Pairing* section, **Matter** block. Scan the *QR code* or type the *manual pairing code*: the result is the same.

![matter-non-appaire](../images/hb2-matter-non-appaire.png)

>The HomeKit QR code and the Matter one are different: make sure you use the one in the **Matter** block.

>The bridge accepts its first pairing for 48 hours after the daemon starts. After that, restart the daemon.

### Google Home

Google only accepts an uncertified bridge if it is declared in a project under your name. You only have to do this once, **with the same Google account as the Google Home app**:

1. Open the [Google Home Developer Console](https://console.home.google.com/projects){:target="_blank" rel="noopener"} and create a project.
2. Add a *Matter* integration to it and choose a device type (*Bridge* if it is offered).
3. Under *Vendor ID*, choose *Test VID*, then `0xFFF1`. Under *Product ID*, enter `0x8001`.
4. Save. There is nothing to publish.

Then, in the Google Home app: *Devices* > *Add* > *Matter-enabled device*, then scan the QR code.

### Amazon Alexa

In the Alexa app: *Devices* > *+* > *Add Device* > *Matter*, then scan the QR code.

### Samsung SmartThings

In the SmartThings app: *+* > *Add device*, then scan the QR code.

### Apple Home

Only do this if you do not use the HomeKit bridge in Home (otherwise everything will be there twice):

1. *+* > *Add Accessory*, then scan the QR code of the **Matter** block.
2. Confirm that you want to add the uncertified accessory.
3. Put the accessories in their rooms.

>In Home, the bridge is called "Matter Accessory" instead of the name given in the plugin: the app does not use that name. The accessories do keep theirs.

Adding a second app
--------------------------------

The same Matter bridge can be in several apps at once. But **the plugin's QR code and code only work for the first one**. For the next ones, an app that is already paired gives you a new code:

* **Home**: in the bridge settings, turn on pairing mode;
* **Alexa**: in the device settings, *Other Assistants and Apps* > *Add Another*;
* **Google Home, SmartThings**: in the device settings, the Matter sharing option.

Enter this code in the new app right away: it is only valid for a few minutes.

>In Home, a bridge already added by another app on the iPhone is found in *Add Accessory* > *More Options*.

Below the codes, the **Matter** block shows the apps that added the bridge, with the name they gave it:

![matter-appaire](../images/hb2-matter-appaire.png)

>*iOS (sharing)* is added automatically by the iPhone or iPad during pairing, so that the bridge can be shared with other apps. It counts in the number of controllers, but it is not an extra device. *Non-certified controller* is a home automation program (Gladys, a plugin…).

Devices sent in Matter
-----------------------------

There is nothing more to configure: a device *sent to Homebridge* goes to HomeKit **and** Matter, with the same generic types and the same settings.

Each app shows the types it knows:

|In Jeedom|Apple Home|Google Home|Amazon Alexa|Samsung SmartThings|
|---------------|:------:|:------:|:------:|:------:|
|Lights|✔|✔|✔|✔|
|Outlets, switches, scenarios|✔|✔|✔|✔|
|Modes, push buttons, shutters without a state|✔|✔|✔|✔|
|Shutters|✔|✔|✔ (4)|✔|
|Locks|✔|Partial (1)|✔|✔|
|Thermostats|✔|✔|✔|✔|
|Fans|✔|✔|✔|Partial|
|Temperature, humidity, brightness, weather|✔|✔|✔|✔|
|Door, window, motion, presence|✔|✔|✔|✔|
|Smoke, CO|✔|✔|✔|✔|
|Water leak, flood|✔|✖|✔|✔|
|Air quality, CO2, PM2.5|✔|✔|✔ (4)|✔|
|Programmable switches, doorbells|✔|✖|✔|✔|
|Garages, gates, motorized windows|✖|Partial (2)|✖|✔|
|Speakers|✖|✔|✖|✔|
|Taps, irrigation, valves|✖|✖|✖|✔|
|Power, consumption, production|Partial (3)|Not checked|✖|Not checked|

(1) Google Home does not allow a Matter lock to be unlocked without a PIN code.<br/>
(2) Only in the Android app.<br/>
(3) From iOS 27, and power only on outlets. In the Energy section, the devices of a bridge only count in the total.<br/>
(4) Amazon lists neither the tilt of shutters nor CO2.

>Situation in December 2026, according to the apps' documentation ([Google](https://developers.home.google.com/matter/supported-devices){:target="_blank" rel="noopener"}, [Amazon](https://developer.amazon.com/docs/alexaplus/smarthome/supported-matter-device-categories.html){:target="_blank" rel="noopener"}) and community feedback. These lists change as the apps are updated: a device missing today may appear later, without changing anything in Jeedom.

**What is not sent in Matter**: the alarm, sirens, camera images, pressure, noise, UV, wind, rain, shocks, tampering and "Info/Generic" generic types. They remain available in HomeKit.

Details by device type
----------------------------

* **Lights**: simple on/off without *Action/Light Slider*, dimmer with it. Color and color temperature are added if the device has both the info **and** the action. A color light without a color temperature action still offers whites: they are sent as a color.
* **Scenarios**: one outlet per scenario, like the HomeKit switches.
* **Shutters**: position, direction of movement, and slat tilt (only one in Matter: the horizontal one if the device has both). The stop button uses *Action/Shutter Button Stop*; without this command, it does nothing.
* **Shutters without a state**: one outlet per button (Up, Down, Stop) that turns itself off.
* **Locks**: lock and unlock. Without *Action/Door lock Button Close*, the app refuses to lock and nothing is sent.
* **Fans**: off, low (33 %), medium (66 %), high (100 %), and the speed in % with *Action/Fan Rotation Speed*.
* **Garages, gates, motorized windows**: open and close. Stop is refused (Jeedom has no generic type for it), and a window cannot be sent to a percentage. With a toggle button, the pulse is not sent if the gate, garage or window is already in the requested state.
* **Taps, irrigation, valves**: open and close. The duration requested by the app is sent to *Action/Generic valve Duration* if it exists.
* **Thermostats**: the setpoint, and the Heat and Off modes, plus Cool if it is configured in the plugin's mode customization. There is no Auto mode, because Matter requires two setpoints for it: Jeedom's Auto or manual mode is shown as Heat (or Cool, if the thermostat is currently cooling). Heat starts the configured Heat mode or, failing that, the Auto mode. A mode without a command is refused.
* **HC thermostats**: both setpoints, and the modes chosen in the plugin's mode customization. A mode without a command is refused, and Auto is not offered if it is hidden. Matter requires the cooling setpoint to be at least equal to the heating one.
* **CO**: the alarm, and the level in ppm if the device has it. A combined smoke and CO detector gives two accessories.
* **Air quality**: the quality, with the same thresholds as in HomeKit, plus the CO2 (ppm) or PM2.5 (µg/m³) level if the device has it.
* **Programmable switches and doorbells**: a single accessory per device, with one button per number. Only the configured presses (single, double, long) are offered in automations. A doorbell is a single-press button.
* **Push buttons and Action/Generic**: an outlet that turns itself off.
* **Modes**: one outlet per mode, on when it is the current mode. Turning it off goes back to the previous mode.
* **Speakers**: volume, and mute or unmute.
* **Power, consumption and production**: added to the accessory when the device has only one thing to control (outlet, light, shutter…). Otherwise (meter, three-phase…), they have their own accessory. *Info/Electricity Production* only exists in Matter. A consumption without a power reading is not tracked in Matter.
* **Battery**: the level and the charging state are added to each accessory of the device.
* **Weather**: temperature and humidity.

>After a command, the app immediately shows the requested state. If the device did not follow, its real state comes back a few seconds later (20 seconds for a lock).

Name, room and changes
---------------------------

* **Name**: that of the device, or its nickname. Matter limits it to 32 characters, and an accented letter counts double: a name that is too long is cut.
* **Room**: Jeedom's rooms are not transmitted, so you have to put the accessories in rooms in each app. To help you find your way, the Jeedom room and name are given in the accessory's *manufacturer* field.
* **Identify**: if the app offers to identify an accessory, its name is written in the *homebridge_daemon* log and shown on the plugin's configuration page if it is open.
* **Restarting the daemon**: the accessories take the current state from Jeedom.
* **Device removed, disabled or unticked**: it also disappears from Matter at the next restart.
* **Power, consumption or battery added to a device already in Matter**: it does not appear by itself, and the log says so. Untick the device, restart the daemon, tick it again and restart once more. You will have to put it back in its room.
* **Number of accessories**: the limit of 149 on the HomeKit bridge stays the same, because both bridges share the same devices.

Removing or recreating the Matter bridge
---------------------------------

To stop using an app, simply delete the bridge in it. If it is no longer in any app, restart the daemon: the plugin's QR code can be used again. With Home, a trace may remain: delete it too in the iPhone Settings > General > Matter Accessories (or *Matter* > *Accessories* depending on the iOS version).

To start from scratch, use the *Repair Matter* button in the *Troubleshooting* section: a new bridge is created, with a new QR code. The HomeKit bridge is not affected. First remove the old bridge from **all** the apps.

Installing plugins for Homebridge
=====================================

>Warning: for advanced users who understand English.

Sometimes the generic types are not enough to bring your device in, because its behavior is not **generic** but really **specific**, or because no Jeedom plugin exists for it. In those cases, you can use a "*plugin for Homebridge*".

>**A word on vocabulary**: as you can see, it is easy to get lost with the word plugin... which plugin are we talking about? For Jeedom? For Homebridge? So here are the names used below:

* ***Plugin for Homebridge***: a module added to Homebridge to connect to your device.
* ***Homebridge plugin***: the Jeedom plugin called Homebridge, installed on Jeedom from the Market.
* ***Jeedom xxx plugin***: an xxx plugin installed on Jeedom from the Market (or elsewhere)

The Homebridge software was designed to be modular, and you can add modules (plugins) to it that connect directly to your devices (one example is the *plugin for Homebridge* called homebridge-camera-ffmpeg, which is already included in the dependencies and lets you import your cameras from the *Jeedom camera plugin*). Another example are the plugins
and homebridge-alexa (also pre-installed), which are a bit different from the others; see the [Tutorial for homebridge-gsh on Community (in French)](https://community.jeedom.com/t/tuto-homebridge-et-google-smart-home/13855){:target="_blank" rel="noopener"} and the [Tutorial for homebridge-alexa on Community (in French)](https://community.jeedom.com/t/homebridge-et-homebridge-alexa-question-sur-les-noms/66104/15){:target="_blank" rel="noopener"}.

![schema partiel](../images/partialSchema.png)

>Some *plugins for Homebridge* also offer Matter: this is mentioned in their documentation. Their devices may then have their own Matter QR code.

First method (through the plugin configuration)
----------------

>This method works both at home (locally) and remotely, because it uses the usual Jeedom interface.

To add a *plugin for Homebridge*, you first need to find the plugin that suits you... Search this list: [http://www.homebridge.io](http://www.homebridge.io){:target="_blank" rel="noopener"}, then "Find a plugin" (there are hundreds of them!!). You may find several: compare them and look at the ones that were updated recently, that are still active, and that have the features you want.
![findAPlugin.png](../images/findAPlugin.png)

Once you have found the right one, go to the configuration of the *Homebridge plugin* and click the "*Plugins for Homebridge*" button. ![bouton-plugins](../images/hb2-bouton-plugins.png)

Type the plugin's name (with or without the leading homebridge-, or @author/homebridge-xxx for a plugin published under its author's name), click "Search", check on the card that it says it is compatible with your installation, then click "Install".

![fenetre-plugins](../images/hb2-fenetre-plugins.png)

First step done ;-) The GitHub page of the *plugin for Homebridge* you found probably mentions a command like npm install ... **do not run it!** This first step did it for you :-) (some also explain how to install Homebridge; as you can guess, that is already done too...)

![noNPM](../images/noNPM.png)

Second step: we need to provide the configuration of the *plugin for Homebridge*... On their GitHub, most plugins give a JSON configuration structure. If the plugin offers a form in Config-UI-X (*Configure* button in *Plugins for Homebridge*), that is the simplest way, from your local network. Otherwise, copy it into a new block of the **Platforms** or **Accessories** tab (*Platforms and Accessories* button of the Homebridge plugin configuration, then *Add a platform* or *Add an accessory*).

![bouton-plateformes](../images/hb2-bouton-plateformes.png)

![fenetre-plateformes](../images/hb2-fenetre-plateformes.png)

The *plugin for Homebridge* may not be a platform but an accessory

![thisIsAccessory](../images/thisIsAccessory.png)![thisIsPlatform](../images/thisIsPlatform.png)

In that case, add it to the **Additional accessories**

>Careful: copy only the platform object (an object starts with { and ends with }), not the whole platforms array (with an s!!). (Same with accessories and accessory)

![onlyPlatform](../images/onlyPlatform.png)![onlyAccessory](../images/onlyAccessory.png)

>Each platform (or accessory) has its own block: to add another one, click *Add a platform*; there is no separator to add any more.

>Careful: the JSON format is quite hard to write; make sure you copy the " and the , at the end of the lines, etc.!!! Each block is checked as you type and shows the error.

![bloc-erreur](../images/hb2-bloc-erreur.png)

Once copied, it must be adapted to your system... change logins/passwords, keys, IPs, etc. (I cannot help you with this part... each *plugin for Homebridge* has its own specifics... read the instructions on that plugin's GitHub carefully...).

When this is done, you can save and restart the daemon... and pray ;-) No, actually, look at the homebridge_daemon log, which tells you if there are errors (normally the lines start with the plugin's name in square brackets...).

![logEx](../images/logEx.png)

If you get errors, it is usually a password, key or IP problem... check your data, and the GitHub page to see how to obtain it. If you still cannot solve it, you can post on Community with the **#plugin-homebridge** tag so that I can see whether everything looks consistent... if it does, I will most likely send you to the GitHub of the *plugin for Homebridge* in question so that you can ask them (in English...). **(You will understand that I cannot provide support for hundreds of plugins developed by lots of people around the world...)**

If everything goes well, that's it: you have configured your *plugin for Homebridge*! Enjoy ;-)

Second method (through the Config-UI-X interface)
--------------------------------------------------------

>This method only works from home (locally), because this interface uses a different port from Jeedom (33221) and so, by default, cannot be reached (through the Jeedom DNS, for example) without port forwarding (not recommended!) or a reverse proxy (already better :))

The **Config-UI-X** interface was recently added to the *Homebridge plugin*; it is available through the following button:

![bouton-configuix](../images/hb2-bouton-configuix.png)

The plugin can also be installed from the "Plugins" tab of this interface; search in the bar at the top:

![cuixPlugins](../images/cuix-plugins.png)

And click "install".

![pluginEx](../images/pluginEx.png)

Once the *plugin for Homebridge* is installed, either it has no Settings (in that case, click "Open Config Editor" and refer to the first method for the rules on writing in the JSON configuration file (except for the \| of course))

![manualPlugin](../images/manualPlugin.png)

or it has a "Settings" button to help you configure it (unfortunately in English, not translatable yet):

![pluginExOK](../images/pluginExOK.png)

When you have finished the configuration, click Save at the bottom of this window.

![enregistrer](../images/enregistrer.png)

Now simply restart the daemon so that the new configuration is applied; you can do it either in Jeedom or in the interface with the power button at the top right

![image](https://user-images.githubusercontent.com/28622481/211325734-f348d49f-da65-4e16-a79d-2898fa191ba0.png)



Troubleshooting
=================

Support
-------
**Please use the forum, create *one* topic per request, and read the other topics if they look like yours (those created after this plugin was released, that's only logical :-))**

Important point for multi-outlets/multi-relays
------------------------------------------

>The references to the state in the actions are essential if you have a device with several similar states (multi-outlet, multi-relay)!! Otherwise, the state cannot be linked to its actions.

For a "virtual" device:

![RefEtat](../images/reference-etat.png)

For a physical accessory (Fibaro's Dimmer 2, for example):

![Dimmer](../images/ref2.png)

FAQ
----

**-> The Homebridge bridge does not appear in the Home app!**

>Check that the status of the Homebridge daemon is OK.

![demon-homebridge.png](../images/demon-homebridge.png)

>To add your Jeedom to HomeKit with a compatible app (Home or Eve, for example), check that your iOS device is connected to the same network as your Jeedom. (There must be **no routing** between Jeedom and your iOS device)

![page-configuration](../images/hb2-matter-page-configuration.png)

**-> The Homebridge daemon will not start!**

>Check that you have the latest version of the dependencies. If in doubt, you can reinstall them by clicking "Restart". If reinstalling the dependencies does not work or shows an error in the dependencies log, unfold the *Troubleshooting* section at the bottom of the plugin's configuration page and click *Repair & Reinstall*.

![dependances-homebridge](../images/dependances-homebridge.png)

**-> My device does not appear in Homebridge!**

>Check that the "Send to Homebridge" box is ticked in the room's configuration in the Homebridge plugin.

**-> The "Send to Homebridge" box is ticked but my device still does not appear!**

>Check in your device's configuration that it is enabled and assigned to a room.

<br/>

>Check that the generic types are set correctly. Each device sent to Homebridge must have at least one "State" generic type.

![ypegelumi](../images/ypegelumi.png)

>Look at the device in the window of its room. If it is red, an error prevented it from being created when the daemon started: it is shown on its card. If it was already in Home, it stays there with "No Response", with its room and its automations, until the error is fixed. The other devices are not affected.

**-> My Homebridge does not run the commands!**

>Make sure the plugin is up to date. Check the generic type of the command.

**-> I do get a device's state but cannot control it!**

>Check that the generic types are set correctly. The types must be consistent with each other. If you have the type "Info/Light State", check that the actions have types such as "Action/Light Button On", etc. See also the reference to the state (the important point above)

**-> The message "No Response" appears in the Home or Eve app on several devices**

![sans-reponse](../images/sans-reponse.png)

1. Restart your iPhone, iPad or Mac (the one showing "No Response"). If this does not solve it, go to the next point.
2. If you have HomeKit home hubs (iPad (if old HomeKit architecture)/Apple TV/HomePod), restart them all!
3. If you have no HomeKit home hub (iPad (if old HomeKit architecture)/Apple TV/HomePod), check that you are connected to the same network as your Jeedom. (The HomeKit protocol does not support routing)
4. If this does not solve it, restart your internet box/router.
5. If this does not solve it, check that the daemon is running. If it is not, restart it. Check that there are no errors in the log.
6. If this does not solve it, run a repair: *Repair* button in the *Troubleshooting* section (to be unfolded) at the bottom of the plugin configuration (the bridge must be removed from Home).
7. If this does not solve it, you have a network problem: make sure multicast/multicast DNS/mDNS is enabled all the way between Jeedom, your iPhone/iPad/... and your HomeKit home hub (iPad (if old HomeKit architecture)/Apple TV/HomePod). No routing between these three devices is supported. Also try the IGMP Snooping setting: if it is on, turn it off, and vice versa (but keep it consistent across your devices).

**-> Adding the Matter bridge fails or the bridge is not found**

1. Look at the plugin's status banner: it checks IPv6, Docker, the system time and that the bridge has started.
2. Check that the phone, the hub and Jeedom are on the same network (no VLAN, no guest network, no active VPN on the phone).
3. Check that you are scanning the QR code of the **Matter** block, not the HomeKit one.
4. Is the bridge already in another app? The plugin's code only works for the first one: see *Adding a second app*.
5. Has the daemon been running for more than two days without the bridge being added? Restart it: the bridge only accepts a first pairing for 48 hours after it starts.
6. With Google Home, check the project in the Google Home Developer Console: same Google account, *Vendor ID* `0xFFF1` and *Product ID* `0x8001`.
7. As a last resort, use *Repair Matter* in the *Troubleshooting* section, then add the bridge with the new QR code.

**-> A device is in HomeKit but not in my Matter app**

>The app may not know this type of device: see the table in the *Devices sent in Matter* chapter. If the type is supported, check in the homebridge_daemon log that there is no error when the accessory is created.

**-> My devices appear twice in Home**

>The HomeKit and Matter bridges have both been added to Home. Remove one of them (preferably keep HomeKit).

**-> A command fails or the state goes back**

>Look at the homebridge_daemon log: if the command does not exist in Jeedom, it says « rien n'est envoyé » (nothing is sent) and gives the missing generic type.

>The logs contain a lot of information; the next chapter explains how to read them.

Reading the Homebridge logs
-----------------------------------

<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 1 (111)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ Accessoire visible, pas coché pour Homebridge
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ KO : Accessoire Ignoré
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>Accessory 1 is visible but the "Send in Homebridge" box is not ticked. The accessory will therefore not be added to Homebridge.

<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 2 (222)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ Nouvel accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ OK : Ajout de l'accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>
or
<pre><code>----
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 2 (222)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] │ OK :  Mise à jour de l'accessoire (Accessoire 2)
[Mon Jul 17 2017 19:35:08 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>Accessory 2 is visible and the "Send in Homebridge" box is ticked. The accessory will therefore be added to Homebridge.

<pre><code>----
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 3 (333)
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Info/Prise Etat"
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] │ Accessoire sans Type Générique
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] │ KO : Accessoire Ignoré
[Mon Jul 17 2017 19:45:27 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>Accessory 3 is visible and the "Send in Homebridge" box is ticked. But there is no "State" generic type (or it is not visible). The accessory will therefore not be added to Homebridge. To fix this, add the generic type "Info/Outlet State" to the accessory (or tick the "visible" box).

<pre><code>----

[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] ┌──── Maison > Accessoire 4 (444)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Info/Lumière Etat" ou "Info/Lumière Couleur"
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] [WARN] Pas de type générique "Action/Prise Bouton On" ou reférence à l'état non définie sur la commande On
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] │ Nouvel accessoire (Accessoire 4)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] │ OK : Ajout de l'accessoire (Accessoire 4)
[Mon Jul 17 2017 19:49:49 GMT+0000 (UTC)] [Jeedom] └─────────
----</code></pre>

>The generic types are inconsistent. The "action" types do not match the "info" type. To fix this, change the accessory's generic types so that the action and info types are consistent.

<pre><code>----
HAP Warning: Characteristic E863F129-079E-48FF-8F27-9C2605A29F52 not in required or optional characteristics for service 00000080-0000-1000-8000-0026BB765291. Adding anyway.
----</code></pre>

>You can ignore this warning.

<pre><code>----
sh: 1: homebridge: not found
----</code></pre>

>The Homebridge dependencies are not installed or some files are missing. Click "Restart"

![dependances-homebridge](../images/dependances-homebridge.png)

<pre><code>----
[12/25/2026, 4:10:00 AM] [Jeedom] [INFO] [Commande de Matter] Nom:Volet salon(d1383075-0a3a-4bd7-bc78-4d8510e04a62):40%
[12/25/2026, 4:10:01 AM] [Jeedom] [INFO] [Commande envoyée à Matter] Cause de modif: "Etat" (1796) Envoi position:40% dans Volet salon
----</code></pre>

>The first line is a request from a Matter app. The second is a Jeedom state sent to Matter, with the Jeedom command that caused it and its ID.

<pre><code>----
[12/25/2026, 4:10:00 AM] [Jeedom] [INFO] [Matter] Lampe bureau : état remis à jour (onOff, levelControl)
----</code></pre>

>The lamp's state had changed while the daemon was stopped: it was corrected at startup.


Configuration examples
=========================

Light
-------

Accessory type: Fibaro Dimmer 2 (Z-Wave)

![lumiere](../images/lumiere.png)

Accessory type: Nodon double contact (EnOcean)

![lumiere-2](../images/lumiere-2.png)

If both contacts are used, copy the generic types of On-1 to On-2, Off-1 to Off-2 and Etat-1 to Etat-2.

**Example of a simple light with 3 commands: binary state info (0 or 1)/on button/off button:**

|Generic type|Command to apply it to|
|--------------|-----------------------------|
|Info/Light State|The info command giving the binary state of the light<br/>0 = Off<br/> 1 = On|  
|Action/Light Button On|The command that turns the light on|
|Action/Light Button Off|The command that turns the light off|

<br/>
**Example of a dimmable light (separate state and brightness):**

|Generic type|Command to apply it to|
|--------------|-----------------------------|
|Info/Light State|The info command giving the binary state of the light<br/>0 = Off<br/> 1 = On<br/>**This generic type MUST be used, otherwise your device will not be seen as a light!**|
|Info/Light Luminosity|The info command giving the brightness value|
|Action/Light Slider|The action command that changes the brightness|
|Action/Light Button On|The command that turns the light on|
|Action/Light Button Off|The command that turns the light off|

<br/>
**Example of a dimmable light, with a single command giving both the state and the brightness:**

|Generic type|Command to apply it to|
|--------------|-----------------------------|
|Info/Light State|The info command giving the brightness value, which also tells whether the light is on:<br/>0 = Off<br/> other than 0 = On<br/>**This generic type MUST be used, otherwise your device will not be seen as a light!**|
|Action/Light Slider|The action command that changes the brightness|
|Action/Light Button On|The command that turns the light on|
|Action/Light Button Off|The command that turns the light off|

Temperature and humidity
---------------------------

Accessory type: Oregon sensor (RFXCOM) and Xiaomi Aqara

![temperature](../images/temperature.png)

Opening sensor
----------------------

Accessory type: Fibaro sensor (Z-Wave)

### Window #

![fenetre](../images/fenetre.png)

If a temperature sensor is used, set "Info/Temperature" on the Temperature command.

### Door #

![porte](../images/porte.png)

If a temperature sensor is used, set "Info/Temperature" on the Temperature command.

Leak sensor
------------------

Accessory type: Fibaro sensor (Z-Wave)

![fuite](../images/fuite.png)

Smoke detector
--------------------

Accessory type: Fibaro sensor (Z-Wave)

![fumee](../images/fumee.png)

Roller shutters
----------------- 

Accessory type: Fibaro FGR-222 (Z-Wave)

![volet](../images/volet.png)

Garage door
-----------------

Accessory type: Aeotec - Garage door controller (GEN5) (Z-Wave)

![garage](../images/garage.png)

Programmable switch
-----------------------

### Multi-value programmable switch #

Accessory type: NODON Z-Wave Plus wall switch

![bouton](../images/bouton.png)

The table above gives the values returned by the switch for each type of press. Copy these values into the plugin settings.

![tg-inter](../images/tg-inter.png)

Here is the result in the Home app:

![inter01](../images/inter01.png)
![inter02](../images/inter02.png)

Accessory type: Xiaomi Aqara single-click button

![bouton-xiaomi](../images/bouton-xiaomi.png)

### Binary programmable switch #

This generic type has 3 options (single click, long click and double click). The accessory must have one info command per generic type. This command must be binary.

Accessory type: NODON EnOcean wall switch

The NODON EnOcean switch has 4 info commands (bt1, bt2, bt3 and bt4). Each one is binary:

![enocean](../images/enocean.png)

Here are the settings for this accessory:

![tg-bouton02](../images/tg-bouton02.png)

Homebridge will create 1 accessory with 4 buttons:

![bt01](../images/bt01.png)

Accessory type: EDISIO 4-button switch:

This accessory has 2 actions per button, but with 2 different binary IDs (1 ID per action).

![edisio](../images/edisio.png)

Here are the settings for this accessory:

![edisio02](../images/edisio02.png)

Homebridge will create 1 accessory with 4 buttons and 2 actions per button:

![edisio03](../images/edisio03.png)

Push button
------------------------------------------------

This generic type is used by accessories that do not need state feedback. A push button is the perfect example.
In this example, simply pressing the push button runs a script (with the Script plugin).

The push button is created with the Virtual plugin.

![BP](../images/bp.png)

Here are the settings for this accessory:

![TGBP](../images/tgbp.png)

In the Home app, the push button is shown as a switch. Tapping it runs the script and the switch goes back to OFF (0) by itself.

>Camera commands (Zoom in, Zoom out, Up, Down, Left, Right, Presets) and Action/Generic commands (of type "Default") are automatically created as push buttons.

Virtual
--------

Accessory type: latching switch with the Virtual plugin

![virtuel](../images/virtuel.png)

![virtuel-tg](../images/virtuel-tg.png)

Camera
------

Homebridge supports cameras.

![camera2.](../images/camera2.png)

Tap the snapshot of the camera you want to show it full screen and live!

![camera3](../images/camera3.png)

Depending on your hardware, the quality of the stream may vary. For example, on a NUC gen7 core i7, it is almost live! The latency is very low.

### Photo notification #
Cameras can show a notification when a motion sensor detects movement.

![notif](../images/notif.jpg)

**Before iOS 13**: the camera and the sensor had to be in the same room, with the sensor's notifications enabled.

**Since iOS 13**: the motion sensor must be part of the same device. To work around this:
1. Add *"motion":true,* to **your camera's JSON** as in the example (this creates a "virtual" motion sensor and switch in your camera. Turning the switch on triggers the camera's built-in sensor).
2. Create an **automation** in Home that turns on the camera's switch when your Jeedom motion sensor is triggered.
3. **Enable notifications** in the camera (gear icon > Notifications).
4. Trigger your Jeedom motion sensor: you get a notification

<pre><code>
{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Salon",
	 "motion":true,
         "videoConfig":{
            [...]
         }
      }
   ]
}
</code></pre>

> More information here: [Homebridge-Camera-FFMPEG wiki](https://sunoo.github.io/homebridge-camera-ffmpeg/automation/switch.html)

### Configuration examples #

The cameras described below have been tested, so they work in Homebridge.

Cameras are added through the red "Additional Homebridge platform" button.

![plateforme-hb](../images/plateforme-hb.png)

Then add the configured cameras from the "Home" menu of the "Home" app: tap the "+" button, then "Add Accessory". Scan the plugin's Homebridge PIN code and select the camera to add (careful: do not scan the QR code, otherwise the message "Accessory already added" appears and adding it is not possible).

>Since homebridge-camera-ffmpeg > 2.0.0, cameras are added automatically: no need to add them manually any more!!!

### Foscam C1 #

>This camera causes problems because of a non-compliant pixel size, so it is almost impossible to get it working properly: it is not recommended!

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Salon",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:554/videoMain",
            "stillImageSource":"-i http://192.168.1.121:88/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30,
            "vcodec": "h264"
         }
      }
   ]
}</code></pre>

Replace xxx.xxx.xxx.xxx with the camera's IP address, login with the camera's login and password with the camera's password.

### Foscam C1 V2 #

>This camera causes problems because of a non-compliant pixel size, so it is almost impossible to get it working properly: it is not recommended!

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Its name",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:Portrtsp/videoMain",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:Port/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30
         }
      }
   ]
}</code></pre>

Replace xxx.xxx.xxx.xxx with the camera's IP address, login with the camera's login and password with the camera's password.

### Foscam FI9821P #

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"its name",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:Port/videoMain",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:Port/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30
         }
      }
   ]
}</code></pre>

Replace xxx.xxx.xxx.xxx with the camera's IP address, login with the camera's login and password with the camera's password.

### Foscam FI9803 V3 #

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Its name",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:Portrtsp/videoMain",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:Port/cgi-bin/CGIProxy.fcgi?cmd=snapPicture2&usr=login&pwd=password",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30
         }
      }
   ]
}</code></pre>

### wanscam rtsp HW0043 #

<pre><code>{
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Arrière",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:554/1",
            "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx/web/tmpfs/snap.jpg",
            "maxStreams":2,
            "maxWidth":1280,
            "maxHeight":720,
            "maxFPS":30,
            "vcodec": "h264"
         }
      }
   ]
}</code></pre>

Replace xxx.xxx.xxx.xxx with the camera's IP address, login with the camera's login and password with the camera's password.

### Dlink DCS-5020L #

<pre><code>{
  "platform": "Camera-ffmpeg",
  "cameras": [
	{
	  "name": "Camera Cellier",
	  "videoConfig": {
		"source": "-f mjpeg -i http://login:password@xxx.xxx.xxx.xxx/mjpeg.cgi",
		"stillImageSource": "-f mjpeg -i http://login:password@xxx.xxx.xxx.xxx/image/jpeg.cgi",
		"maxStreams": 2,
		"maxWidth": 640,
		"maxHeight": 480,
		"maxFPS": 30,
            "vcodec": "h264"
	  }
	}
  ]
}
</code></pre>

Replace xxx.xxx.xxx.xxx with the camera's IP address, login with the camera's login and password with the camera's password.

### DCS-932L #

<pre><code> {
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera Garage1",
         "videoConfig":{
            "source":"-i http://login:password@xxx.xxx.xxx.xxx:port/video.cgi",
 "stillImageSource":"-i http://login:password@xxx.xxx.xxx.xxx:port/image.jpg",
           "maxStreams":5,
     "maxWidth": 1280,
      	"maxHeight": 720,
"vcodec": "h264_omx",
            "maxFPS":30
         }
      }
   ] 
} 
</code></pre>

Replace xxx.xxx.xxx.xxx with the camera's IP address, login with the camera's login and password with the camera's password. Thanks to gui59169 for the integration of this camera.

###  Synology Surveillance Station #

<pre><code> {
   "platform":"Camera-ffmpeg",
   "cameras":[
      {
         "name":"Camera-Salon",
         "videoConfig":{
            "source":"-rtsp_transport tcp -i rtsp://login:password@xxx.xxx.xxx.xxx:554/Sms=CAMID.unicast",
            "stillImageSource":"-rtsp_transport tcp -i rtsp://login:password@IP:554/Sms=CAMID.unicast -updatefirst",
            "maxStreams":2,
            "maxWidth":2688,
            "maxHeight":1520,
            "maxFPS":20,
            "vcodec": "h264"
         }
      }
   ]
}
</code></pre>

Replace xxx.xxx.xxx.xxx with the camera's IP address, login with the camera's login and password with the camera's password. Thanks to mguyard for the integration of this camera.

In Surveillance Station, right-click the camera, then choose "Share streaming Path"

### Netatmo Welcome #

This camera is due to become officially HomeKit compatible during 2018.
It can nevertheless be added to Homebridge.

<pre><code>{
  "platform": "Camera-ffmpeg",
  "cameras": [
		{
		"name": "Camera Name",
	  "videoConfig": {
			"source": "-i http://xxx.xxx.xxx.xxx/Local_Access_Key/live/files/high/index.m3u8",
			"stillImageSource": "-i http://xxx.xxx.xxx.xxx/Local_Access_Key/live/snapshot_720.jpg",
		"maxStreams": 2,
     "maxWidth": 1280,
      	"maxHeight": 720,
			"maxFPS": 30
			}
		}
	]
}</code></pre>


Replace xxx.xxx.xxx.xxx with the camera's IP address and Local_Access_Key -> see the capture URL in the Camera plugin /Local_Access_Key/live/snapshot_720.jpg.

![camera](../images/camera.png)

### Setting up several cameras (or platforms) #

To set up several platforms, simply put each configuration in its own block (*Add a platform*).
To set up several cameras, put them both in the "**cameras**" array, separated by a comma (or, to keep it simple, in a new platform: "Camera-ffmpeg"; they are merged automatically).

<pre><code>{
  "platform": "Camera-ffmpeg",
  "cameras": [
	{
	  "name": "Cellier 1",
	  "videoConfig": {
		"source": "-f mjpeg -i http://login:password@adresseIP/mjpeg.cgi",
		"stillImageSource": "-f mjpeg -i http://login:password@adresseIP/image/jpeg.cgi",
		"maxStreams": 2,
		"maxWidth": 640,
		"maxHeight": 480,
		"maxFPS": 30,
            "vcodec": "h264"
	  }
	},{
	  "name": "Salon 1",
	  "videoConfig": {
		"source": "-i http://adresseip/xxxxxxx/live/files/high/index.m3u8",
		"stillImageSource": "-i http://adresseIP/xxxxxx/live/snapshot_720.jpg",
		"maxStreams": 2,
     "maxWidth": 1280,
      	"maxHeight": 720,
			"maxFPS": 30
	  }
	}
  ]
}</code></pre>

And, in another block:

<pre><code>{
    "platform": "Alexa",
    "name": "Alexa",
    "username": "....",
    "password": "...."
}</code></pre>

**The same applies to any other platform, such as the NEST thermostat, Alexa or Google Smart Home.**

### Migrating cameras to homebridge-camera-ffmpeg > 2.0.0 #

Since the latest version of the homebridge-camera-ffmpeg plugin, cameras show up in Home automatically, without having to be added manually. However, if you had already added them manually, you will have duplicates. Here is how to find the old camera and remove it from Home:

![ProcedureMigrationCameras](../images/migrationCameras.png)

(this procedure also appears in the Homebridge configuration if the daemon is running and you have not yet clicked "J'ai fait ces modifications, merci!")


NETATMO weather station
---------------------

Accessory types: indoor module, outdoor module and additional indoor module.

### Indoor module #

![netatmo-1](../images/netatmo-1.png)

### Outdoor module #

![netatmo-2](../images/netatmo-2.png)

### Additional indoor module #

![netatmo-3](../images/netatmo-3.png)

How it looks in Home:

![netatmo-4](../images/netatmo-4.png)

How it looks in Eve, with the graphs:

![netatmo-5](../images/netatmo-5.png)

Info/Generic generic type
---------------------

The "Info/Generic" generic type brings any "info" value of any type into Homebridge. **Some examples are described in this chapter.**

**The information sent to Homebridge must not exceed 64 characters.**

>**Only the Elgato Eve app is compatible with this generic type. Devices using this generic type do not appear in Apple's Home app.**

>**Siri and automations do not work with this generic type**

>**The accessory cannot be renamed**


![custom-2](../images/custom-2.png)


### Use with the Vigilance Météo plugin #

![custom-7](../images/custom-7.png)

![custom-6](../images/custom-6.png)

Specific plugins
===================

"Thermostat" plugin
---------------------

>To configure the "Thermostat" plugin, see its documentation at: (https://doc.jeedom.com/en_US/plugins/wellness/thermostat/).

### Configuration #

The "Heat", "Cool", "Off" and "Auto" modes have to be set up: assign a mode of the "Thermostat" plugin to each HomeKit mode.

For "Off", the command whose name means off (Off, Arrêt, Éteint, Stop…) is suggested automatically; you can choose another one. Without a command for "Off", "Off" in Home does nothing (a warning is written in the log).

>These settings also apply to Matter: only the configured modes are accepted. In Matter, the Auto mode only exists for HC thermostats.

The "Auto" line offers three choices:
* **Send the setpoint again** (default): "Auto" in Home sends the current setpoint again, which puts the Thermostat plugin back into the "Aucun" (none) mode (see **E** below).
* **Hide**: "Auto" is no longer offered in Home (useful for an air conditioner without an automatic mode).
* **A mode command**: "Auto" in Home runs this command (for example an air conditioner's Auto mode). A command named Auto, Automatic… is suggested automatically.

![thermostat](../images/thermostat.png)


### Overview #

![thermostat1](../images/thermostat1.png)

* **A**: Target temperature or setpoint: temperature sent to the Thermostat plugin (switches to Auto mode in Home and Eve / "Aucun" mode on the Thermostat widget)
* **B**: Room temperature: reference temperature for the Thermostat plugin.
* **C**: Command changing setpoint A: raise or lower the temperature with the slider. This also changes the heating mode E, which switches to AUCUN on the Jeedom dashboard.
* **D**: Thermostat status returned by the Thermostat plugin: Stopped (or Disabled or Off) (green circle in Home) / Heating (orange circle in Home) / Cooling (blue circle in Home).

* **E**: Auto mode (in Home or Eve): by default, this is the "Aucun" mode in Jeedom, where the Thermostat plugin decides what to do based on the temperature it receives. This mode lets you set a target temperature with slider C. It can also run a command or be hidden ("Auto" line of the thermostat configuration in the Homebridge plugin)

* **F**: Cool mode: custom mode assigned manually in the thermostat configuration of the Homebridge plugin. It starts the associated mode in the Thermostat plugin. (Goes back to AUTO mode if a target temperature is set)

* **G**: Heat mode: custom mode assigned manually in the thermostat configuration of the Homebridge plugin. It starts the associated mode in the Thermostat plugin. (Goes back to AUTO mode if a target temperature is set)

* **H**: Off: turns the thermostat off (command chosen on the "Off" line of the thermostat configuration in the Homebridge plugin).
* **I**: Lock/Child protection (Eve only): locks the thermostat. (modified)

### Use #

Tapping "HEAT" activates the associated thermostat mode. Same for "COOL".

"Alarme" (alarm) plugin
---------------

>The alarm feature in Homebridge is only compatible (for now) with the Jeedom "Alarme" plugin. To configure the "Alarme" plugin, see its documentation at: https://jeedom.github.io/plugin-alarm/fr_FR/.

**This works with Apple's Home app and with Elgato Eve.**

### Configuration #

In HomeKit, the alarm has 4 modes: "Off", "Night", "Away" and "Home".

![alarme](../images/alarme.png)
![alarmeeve](../images/alarmeeve.png)

The "Off" mode disables all the alarm modes of the "Alarme" plugin. The actions of the "Désactivation OK" tab are run (depending on the mode you are leaving).

![inhibe](../images/inhibe.png)

The other 3 modes are defined in the Homebridge plugin configuration.


![configalarme](../images/configalarme.png)


>The "Jeedom Mode" is the mode of the "Alarme" plugin.

![modealarme](../images/modealarme.png)

Simply assign the "Jeedom Mode" to the Homebridge mode you want.

### Use #

Simply tap the "Alarm" icon in the Home app.

![iconealarme](../images/iconealarme.png)

And select the mode.

![selmodealarme](../images/selmodealarme.png)

The alarm is armed.

On the dashboard:

![alarmeactive](../images/alarmeactive.png)

In the Home app:

![alarmeactive2](../images/alarmeactive2.png)

To turn it off, simply select "Off". The actions defined in the "Désactivation OK" part of the "Alarme" plugin are run.

![desactivationok](../images/desactivationok.png)

If the alarm is triggered, a notification appears on the phone.

![alarmedeclanchee](../images/alarmedeclanchee.png)
![reinitialiseralarme](../images/reinitialiseralarme.png)

To disarm it, tap the "Alarm" icon and select "Off".


The actions defined in the "Réinitialisation" part of the "Alarme" plugin are run.

![reinitialisation](../images/reinitialisation.png)


"Météo" (weather) plugin
---------------

The weather plugin works with the Home and Eve apps. However, Home (and Matter) only shows the temperature and humidity. Eve shows all the information.

![config-meteo](../images/config-meteo.png)

To enable the weather plugin, simply tick the "Send to Homebridge" box. The configuration is automatic.

![meteo-eve](../images/meteo-eve.png)
![meteo-home](../images/meteo-home.png)

"Mode" plugin
---------------------

The Mode plugin is configured automatically by the plugin.
![mode](../images/mode.png)

In the Home app, the modes are shown as switches (outlets in Matter).

![modehk](../images/modehk.png)

To activate a mode, simply turn its switch ON. The switch of the previous mode goes OFF automatically. When you turn an active mode OFF, the previous mode goes back ON.

The modes work with Siri. In the example above, the modes are named:

* **1**: Je suis présent (I am home).
* **2**: Je suis absent (I am away).
* **3**: Nuit (Night).

The plugin automatically adds the word "mode" in front. The switches are therefore named:
* **1**: Mode je suis présent.
* **2**: Mode je suis absent.
* **3**: Mode nuit.

If the original mode name already contains the word "mode" (or "modo" in Spanish), it is not added.

To activate the "je suis absent" mode, ask Siri (in French here): "Dis Siri, Active le mode je suis absent".

![modesiri](../images/modesiri.png)

>Some modes do not work with Siri, such as a Night mode or a Day mode. If you ask Siri to turn on night mode, it turns on Night Shift. You can work around this by asking explicitly: "Hey Siri, turn on the Night Mode switch", or by linking the switch to the "Good Night" scene.


Changelog
=========
[See here](changelog)
