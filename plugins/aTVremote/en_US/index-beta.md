---
layout: default
lang: en_US
title: aTVRemote plugin (beta)
description: Documentation for the beta version of the aTVRemote plugin
---

This plugin lets you monitor and control your **Apple TV** and **HomePod** devices from Jeedom: what’s currently playing (title, artist, album art, progress), play/pause/previous/next, volume, shuffle, repeat, **web radio** on HomePods, and for Apple TV, the remote control, putting it to sleep, and launching apps.

It relies on the [pyatv](https://pyatv.dev/) library (AirPlay and Companion protocols).

Supported Devices
========================

| Device | Models |
|---|---|
| Apple TV | Apple TV 3 (limited features), Apple TV HD, Apple TV 4K (1st through 4th generation, including the 2026 model) |
| HomePod | HomePod (1st and 2nd generation), HomePod mini, HomePod mini 2 (all colors) |

Models that are too new for pyatv (which then only provides the Apple identifier, for example `AppleTV18,1`) are still recognized.

Prerequisites
=========

- **Jeedom 4.4** or later and **Debian 12** or later.
- Not supported: Debian 11 and earlier, Docker, Jeedom Mini+, Raspberry Pi 1 and 2, Raspberry Zero (armv6), 32-bit systems (i386).
- The device must be **on the same network as Jeedom** (without routing: it is discovered via Bonjour / mDNS).
- A **static IP address** for your Apple TV and HomePod is still recommended (DHCP reservation). If it changes, the plugin automatically tracks it and reconnects to the new address.
- A device that has been turned off or is restarting (due to an update, etc.) reconnects automatically as soon as it rejoins the network, without requiring the daemon to be restarted.
- A supported device (Apple TV 3 and later, HomePod) that is detected on the network but hasn't been added yet will be reported once in the message center: add it using the plugin's device search feature.
- On Apple TV: **Settings > AirPlay and HomeKit > AirPlay: Yes**, and **Allow Access: “Anyone” or “Anyone on the same network”**.

What is not possible
-------------------------

- The "Micro" (Siri) button on the remote control.
- On Apple TV 3: sleep mode, long presses, and checking if it’s in sleep mode. Playback information is only retrieved if playback was started from Jeedom (otherwise, querying it would wake it from sleep mode). Tip: Enable automatic sleep mode.
- Randomness and repetition can only be used if the source supports them (see the “Randomness and Repetition” section).

Plugin Configuration
=======================

After installation, enable the plugin and then run the **dependencies**. Jeedom will restart them automatically if any are missing; you should also restart them after an update when the changelog indicates it (a new version of pyatv, for example).

Demon
-----

The plugin uses a Python daemon, which maintains a connection with each device:
- The status (playback, volume, standby, available functions) is received **in real time**, without Jeedom needing to query the devices;
- The **cover art** is retrieved as soon as the song changes. If the device doesn't provide it, it's fetched from elsewhere: from Spotify for a Spotify song, from Apple for an Apple Music song streamed via AirPlay from the Music app on an iPhone, iPad, or Mac. A personal file streamed via AirPlay retains the default image;
- Each command returns its **true result** (see the “Notifications” section);
- Low resource usage: a single process, about 72 MB per device plus a few more MB per device (about 100 MB for 13 devices), and less than half a percent of CPU usage. It runs with a slightly reduced priority: it lets Jeedom take precedence, while remaining responsive even when the machine is under load.

Its log is **aTVremote_daemon**. Upon startup, it displays the date of its file and the version of pyatv, followed by “Connected successfully!” for each device.

Widget Customization
--------------------------

**Scrolling mode for the Title, Artist, and Album fields**: *Alternate* (the text switches back and forth) or *Scroll* (the text scrolls in a loop) when it is too long for the widget. Also works in Safari (iPhone, iPad, Mac).

**Apple Music Store Country**: The country of the store opened via the Apple Music link in the widgets (France by default).

Radios
------

You can create your list of radio stations—available in the **Radio** command and the **Radios** panel of the HomePod widgets—by selecting them from the open directory [Radio Browser](https://www.radio-browser.info/):

- **My Radios**: Your radios, listed in the order they appear. Change the order by dragging a radio (using the handle on the left) or using the arrows, and remove one using the X. The list is **saved immediately**, without needing to click the Save button.
- **Add radio stations**: Select a country (your own country is listed first, followed by French-speaking, Spanish-speaking, English-speaking, German-speaking, Italian-speaking, Portuguese-speaking countries, and all others, or “All countries”) and enter the name of a radio station if needed. All radio stations in the country are listed, with the most popular ones first: the rest load as you scroll through the list. The search ignores uppercase letters, accents, spaces, and hyphens (“franceinter,” “France-Inter,” or “FRANCE INTER” all return France Inter); it searches first by name, then by the station’s genre and region (“rock,” “bruxelles”). A radio station available in a supported format does not display its other AAC streams. A radio station in a format that the plugin cannot play (AAC, etc.) is grayed out.
- **+** adds the radio station after **testing it without playing it**: Jeedom reads a few seconds of the stream and verifies that it responds, that it is indeed **MP3, OGG, or FLAC** (some radio stations listed as MP3 in the directory actually broadcast AAC), and that the data is coming through. The test takes 2 to 4 seconds. If it fails, the reason is displayed (AAC stream, error, web page instead of a stream, blocked stream, etc.) and the button changes to **Add Anyway**.

Every night, the plugin re-reads the address, name, and logo of your radio stations from the directory (a station that changes its address will continue to work). A radio station that is no longer in the directory, or that is reported as down, retains its information.

Adding devices
=====================

Start a **scan** from the plugin page (Plugins > Multimedia > aTV Remote). Each device found is added **disabled and hidden**: open it, enable it, make it visible, assign it to a room, and save. An Apple TV is automatically enabled and made visible once pairing is complete (see below). A new scan updates existing devices (IP, model, OS version).

HomePods are named “… (AirPlay).”

"Equipment" tab
-----------------

- **Name**, **Parent Object**, **Enable**, **Visible**: same as for any Jeedom device.
- **Device, Version, OS, OS Version**: detected automatically.
- **IP**, **MAC**: device address (read-only).
- **Color** (1st-generation HomePod, HomePod mini, and HomePod mini 2): the HomePod’s color as displayed on the widget. HomePod: black, white; HomePod mini: black, white, red, yellow, blue; HomePod mini 2: black, white, green, pink, blue.
- **Volume + / Volume -** (Apple TV): Jeedom commands to use to adjust the TV volume (via an infrared device, Harmony, etc.) when the Apple TV cannot do so on its own.
- **Pairing** (Apple TV): see below.

**HomePods linked to an Apple TV**: No configuration is needed in Jeedom; the plugin automatically recognizes them and tracks changes made in the Home app in real time.

- **Home Theater** (4th-generation Apple TV 4K): HomePods set to Home Theater mode on the Apple TV.
- **Default audio output**: The HomePods (or stereo pair) selected as the default speakers for an Apple TV without Home Theater. They are recognized when the Apple TV enters sleep mode (a one-time AirPlay transmission from the Apple TV does not link them).

In both cases, their widgets are hidden (the Apple TV widget replaces them); they use the Apple TV’s volume and display “Playing via” when they play its audio. If you remove the Apple TV from the Home app or delete the Apple TV from Jeedom, they return to their previous visibility.

On a HomePod in a Home Theater setup, the **Visible** checkbox is locked:

!["Visible" box locked on a HomePod in the home theater](../images/homepod-home-cinema-visible.png)

Pairing Apple TVs
======================

Apple TV devices require a one-time pairing to authorize Jeedom:

- **AirPlay**: remote control, playback, status, album art;
- **Companion** (Apple TV 4 and later): launch apps, turn on/off, keyboard.

HomePods do not need to be paired.

The **Pairing** line for the device indicates its overall status: **Paired** only if all protocols required by Apple TV are paired; otherwise, **To Pair**, with details (for example, “AirPlay ✓ · Companion ✗”).

1. Turn on the TV and Apple TV (not in standby mode) and stay in front of the screen.
2. Click **Pair**: the wizard explains the steps and lists the protocols to pair.
3. For each protocol, Apple TV displays a **4-digit code**: enter it into Jeedom (on your phone, the numeric keypad opens and the code is validated after the 4th digit).
4. The keys are saved, and the connection is automatically reestablished without restarting the daemon. If the Apple TV was still turned off (immediately after detection), it is turned on and made visible.

![Pairing Wizard, AirPlay step](../images/appairage-airplay.png)
![Pairing Wizard, Companion step](../images/appairage-companion.png)

If the code does not appear: make sure the TV is displaying the Apple TV and check the Apple TV's AirPlay settings (see the "Prerequisites" section). The code remains valid for about 3 minutes; the **New Code** button generates a new one. Once everything is paired, the button changes to **Re-pair**.

**Unpair**: Remove the device from Jeedom (its pairing keys will be deleted along with it), then on the Apple TV, go to **Settings > Remotes and Devices > App Remote and Devices**, select “Jeedom AirPlay,” then **Forget This Device**, and do the same for “Jeedom Companion " ("Jeedom" for a pairing made before this version).

The HomePod widget
=================

![HomePod widget playing](../images/homepod-widget.png)
![HomePod widget info panel, showing “Playing via”](../images/homepod-info.png)

- **Cover art** for the track on a blurred background. It remains on screen when playback stops (Playback resumes this track).
- **Progress bar** below the cover; when you hover over it: position, duration, percentage, and time remaining.
- **Indicator** next to the cover: equalizer during playback, loading animation after "previous" or "next" or when the device is loading (20 seconds maximum), and an indicator when the app is stopped.
- **Previous / Next** remain grayed out until the track changes.
- **Volume**: circular slider and + / - buttons.
- **Info Panel** (*i* button, bottom left of the album cover): large cover art, title, artist, and album (scrollable if too long), progress bar, a **Open in Apple Music** link when the song comes from Apple Music, or **Open in Spotify** when it comes from Spotify (nothing for radio or other AirPlay streams), and “Playing via …” when the HomePod is receiving audio from an Apple TV or another HomePod. Closes with the X or Esc key (the text remains selectable for copying).
- **Outputs Panel** (button at the top left of the panel): see “Audio Outputs (multiroom)” below.
- **Radio Panel** (radio button in the upper right corner of the panel): see “Web Radios” below.
- Can be used **with a keyboard and a screen reader**; texts translated into English, German, Spanish, Italian, and Portuguese.
- The same widget appears on the Dashboard and on mobile devices; on touchscreens, the buttons no longer remain “pressed.”

The Apple TV widget
==================

![Apple TV widget playing](../images/atv-widget.png)
![Apple TV Apps panel](../images/atv-apps.png)

- The height of **two HomePod widgets** stacked on top of each other, so they line up with them on the Dashboard.
- **Album art** for the track on a blurred background, with the **remote control** over it (arrows when hovering, selection in the center). In the bottom right corner of the cover art, the **Apple icon** opens the track in Apple Music (only for Apple Music tracks, not for movies or TV shows), and the **Spotify icon** opens it in Spotify for Spotify tracks.
- Below the cover art: a **progress bar** that moves as the track plays (when hovering or tapping: position, duration, and time remaining), followed by the track title, artist, and album (scrolls if too long), and the media type.
- **Indicator**: equalizer during playback, loading animation after "previous" or "next" or when the device is loading (maximum 20 seconds), and an indicator when the app is stopped.
- Menu, Home, Play, Previous/Next buttons (grayed out until a track is changed on the touchscreen), Channel +/-, Volume +/–.
- When Apple TV sends audio to **HomePods** (via the default audio output or AirPlay from Control Center or the Music app), the volume is set to that of the HomePods: + / - adjusts each HomePod by the same amount, the **Volume Slider** sets them all to the same level, and the displayed volume is their average. In **Home Theater** mode (4th-generation Apple TV 4K, configured in the Home app), the Apple TV’s volume matches that of its HomePods; if another HomePod is added, the Home Theater counts it as an additional speaker in the average. See also the **Home Theater** setting on the Apple TV.
- Top left of the cover: **Outputs** panel button; see “Audio Outputs (multiroom)” below.
- Top: Turn on/Standby, current app, and the **Apps** panel button: current app, list to launch an app, **Refresh List** button (Companion pairing required). The panel slides down over the top portion of the widget (all buttons remain visible) and closes after an app is launched or by pressing Esc.
- Can be used **with a keyboard** and a screen reader; texts are translated.
- On Apple TV 3: no sleep mode, no channels, no app launch, no Apple Music link, and no random shuffle or repeat, but a Refresh button.

Internet radio stations
=========

HomePods can play internet radio streams sent via AirPlay audio. Radio stations aren't supported on Apple TV: if a radio stream is sent to an Apple TV that's outputting audio to HomePods, the radio will pause on the Apple TV (the AirPlay audio relayed by the Apple TV doesn't continue).

- **Radio Panel** in the HomePod widget (radio button in the upper-right corner of the widget): your radio stations, selected in the plugin settings, in your chosen order, with their logos, and a search field when the list is long. Tap to play a station. The currently playing station is highlighted, with a button to stop it. Close the panel using the X or Esc key.
- While playing, the **radio logo** becomes the widget's cover art, and its name appears on the widget just as it does on the HomePod. When the radio stops playing, the previous cover art returns, and the widget resumes showing whatever is playing on the HomePod.
- Radio plays **only on the HomePod to which it is sent**: not on other HomePods in a multiroom group, nor on the other HomePod in a stereo pair (HomePods do not relay this audio to other speakers). While the radio is playing, the **Outputs** panel is locked, and output commands are disabled to prevent speakers from appearing to be playing when they aren’t actually broadcasting anything.
- While listening to one of your radio stations, **Next** and **Previous** will skip to the next or previous station in the list (after the last one, it loops back to the first), whether you use the widget or a scenario.
- The radio plays **for an unlimited amount of time**. It stops when you press **Pause** or **Stop**, use the button on the Radios panel, switch to another radio station, or when the device starts playing something else (AirPlay from an iPhone, Siri, etc.). **Play** then sends a simple Play command to the device, which decides what to play next.
- In a scenario: issue a command to control the **Radio** by selecting a station from the list. You can also enter the **name** of a station.
- A stream address that isn't in the list can be launched using the **Custom Command**: `stream_file=https://icecast.radiofrance.fr/franceinter-midfi.mp3`. If the address is for a radio station in the list, its logo will also be displayed.

Logos are downloaded once by Jeedom and served from Jeedom (no calls to third-party sites each time they are displayed). A radio without a logo displays a radio icon.

Announcements with homepTalk
=======================

With the **homepTalk** plugin, its announcements on HomePods (**Speak** commands, sounds) automatically go through aTVremote when it's installed and its daemon is running. No configuration required.

- **Faster**: The announcement starts within 1 to 3 seconds after the action.
- During the announcement, the widget displays **Announcement** as the media type, the announcement text as the title, and the **homepTalk icon** as the artwork.
- After the announcement, the volume returns and **whatever was playing resumes**: music, radio, audio streamed from an Apple TV, or a movie from the home theater. A HomePod that was part of a multiroom group is added back to it.
- **Stereo Pair**: The announcement comes from the HomePod that’s leading the pair. **Home Theater**: It comes from a front HomePod, and its volume applies to the entire home theater system for the duration of the announcement; the movie pauses and then resumes.
- **Multiple announcements in a row** are played one after another, and whatever was playing before the first one resumes after the last one (music that was paused remains paused).
- **Multiple Jeedom systems on the same HomePods**: an announcement interrupted by another Jeedom (or by an iPhone, a Mac, etc.) is replayed from the beginning as soon as the HomePod is free, for up to 30 seconds. When another Jeedom is playing, its name appears in the widget: give each one a different name (**Settings → System → Configuration**, “Name of your Jeedom”).
- **Pause** or **Stop** stops the announcement.
- Announcement regarding the only HomePod that can control a multiroom group while playing Apple Music: the music can skip to another song.

Randomness and Repetition
=======================

They only work if the source supports them. For example, Apple Music played directly on a HomePod does not support them: the HomePod responds with “ok” but does not make any changes. The plugin rechecks the available functions after each song or app change and **grays out** the buttons when they are unavailable (they remain clickable: clicking them rechecks their availability).

Notifications
=============

- A command that is unavailable for the current source (grayed-out button) displays a **notification** on the Dashboard, with no error in the log; a true error (device refusal, no response, invalid parameter) is a command error, which is also visible in the message center and the scenario log.
- A command sent while the daemon is **stopped** displays "aTVremote daemon stopped, command not sent."

Controls Tab
================

Not all commands are displayed by default: you can rename them, choose whether to display them, and rearrange them.

Info
-----

- **Status**: Plain text status: Playing, Paused, Stopped, Loading, Fast-forward/Rewind, Inactive, No Media.
- **Now Playing**: binary, 1 if the device is playing.
- **Not in Sleep Mode** (Apple TV 4 and later): binary; 1 if the Apple TV is on.
- **Title**, **Artist**, **Album**, **Genre**, **Media Type**: information about the currently playing item, if available. **Media Type** can be “Music,” “Video,” “TV,” or “Announcement.”
- **Position**: position and duration, for example `5s/03:50 (2%)`.
- **Artwork URL**: path to the cover art.
- **Repetition** / **Human Repetition**, **Random** / **Human Random**: mode status.
- **Active App**: ID of the currently active app (for example, `com.apple.Music`).
- **Volume Info**: volume from 0 to 100.
- **Hash** (hidden): track ID.
- Hidden, used by the widget, and usable in scenarios:
  - **Shuffle available**, **Repeat available** (HomePod, Apple TV 4 and later): 1 if the current source supports them;
  - **iTunes ID** (HomePod, Apple TV 4, and later): the song's iTunes Store ID (`-` for other sources);
  - **Audio Outputs** (HomePod, Apple TV 4, and others): devices that play audio from this device, separated by commas, along with their names in Jeedom (for example, `Living Room TV, Living Room (AirPlay), Living Room (2) (AirPlay)`);
  - **Playback via** (HomePod): the name of the Apple TV or HomePod that is sending audio to this HomePod; leave blank otherwise;
  - **Audio Outputs (details)** (HomePod, Apple TV 4, and later): status of the Outputs panel in JSON (controlled device, available outputs, current outputs with their volume levels).

These two entries are created when the device is saved (the plugin update creates them for all devices). The link between an audio output and a Jeedom device is established using the device’s output ID, which is recorded when it connects: a device that hasn’t yet connected appears under the name provided by the Apple TV.

Audio Outputs (multiroom)
-------------------------

The **Outputs** panel in the Apple TV (4th generation and later) and HomePod widgets selects which HomePods play the device's audio, just like the AirPlay selector on the iPhone:

- one line for the device itself (**TV (HDMI)** for an Apple TV, **Home Theater** or **Default Output** for an Apple TV with linked HomePods, or the name of the HomePod), followed by one line for each HomePod recognized by Jeedom;
- The checkbox adds or removes the speaker from the output; the slider adjusts its volume when it is part of the output;
- A HomePod always remains on its own output (its line is always checked; only its volume can be adjusted); for an Apple TV, the last output cannot be removed;
- The control panel tracks changes made elsewhere (iPhone, remote control, scenario);
- **HomePod stereo pair**: It plays as a single speaker; both HomePods are selected or deselected together, and adding or removing one adds or removes the pair. A pair often rejects the first attempt to add a speaker: the plugin tries again once. The widget for a HomePod in a pair displays a **chain** icon in the lower-right corner, with the other HomePod in the pair shown in a tooltip, and both widgets play the same song. A pair created or dissolved in the Home app is reflected immediately;
- A HomePod that receives audio from another device (“Playing via …”) cannot create its own group: its control panel displays and adjusts the output of that device (for example, “Apple TV test · TV (HDMI)” at the top), just like on the iPhone. The same applies to its output commands.

![Apple TV Outputs panel: two HomePods checked with their volume levels](../images/atv-sorties.png)
![Apple TV Outputs panel with Home Theater: Home Theater line still checked](../images/atv-sorties-home-cinema.png)

HomePods linked to an Apple TV (Home Theater, Default Audio Output) are not listed separately: they form the **Home Theater** or **Default Output** line, which is always checked. They also cannot be removed using scenario commands. They are reserved for their Apple TV: the Home Theater plays only as a single destination, and its HomePods do not appear in the Outputs panels or in the controls for other devices. A HomePod appears in the lists as soon as the plugin has connected to it for the first time. The same actions are available as commands for scenarios (see “Multiroom in Scenarios” below).

Actions
-------

- **Refresh**: Reads the device status.
- **Play Button**, **Pause Button**, **Stop Button**, **Previous Button**, **Next Button**.
- **Shuffle ON/OFF button**, **Repeat All/Track/OFF button**.
- **Volume + / - Button**, **Volume Control** (HomePod).
- Apple TV 4 and later:
  - **On/Off Button**: wake up, put into standby;
  - **Up/Down/Left/Right/Select buttons**, **Menu button**, **Home button**: remote control;
  - **Channel Up/Down Button**;
  - **App List Update** and **Launch App**: view a list of installed apps and launch one of them (Companion pairing required).
- **Radio** (HomePod, hidden): Plays a radio station from the list; see “Web Radios.”
- Audio outputs (HomePod, Apple TV 4, and more), hidden, for scenarios:
  - **Add an output** / **Remove an output**: Select a HomePod from the list;
  - **Define outputs**: device names separated by commas (for example, `Living Room TV, Kitchen (Airplay)`), including the device name itself if it should continue playing;
  - **Output volume**: `device:volume` (for example, `Kitchen (AirPlay):30`).
- **Custom Command** (hidden): sends one or more raw Python commands, separated by `|` (for example, `features`, `set_volume=30|volume`, or `stream_file=<STREAM address>` for a web radio station).

Multiroom in Scenarios
----------------------------

Output commands are hidden on the widget but available in scenarios, just like all hidden commands. They are triggered on the device that is playing the audio (the Apple TV or the HomePod that is playing); when triggered on a HomePod that is receiving audio from another device (“Play via…”), they affect that device’s output, just like its Outputs panel.

A speaker is identified by the **name of its device** in Jeedom (without the object: `Kitchen (Airplay)`, not `[Kitchen][Kitchen (Airplay)]`; case-insensitive) or by its device ID. The device’s name itself refers to its own output: “TV (HDMI)” for an Apple TV, or “Home Theater” if it has one.

Examples, using an Apple TV in the `Living Room` and HomePods in the `Kitchen (AirPlay)`, `Bedroom (AirPlay)`, and `Office (AirPlay)`:

- **Send music to the kitchen as well**: action `#[Living Room][TV Room][Add an output]#`, select `Kitchen (AirPlay)` from the list.
- **Remove it**: action `#[Living Room][TV Room][Remove an output]#`, select `Kitchen (AirPlay)`.
- **Set the entire group at once**: action `#[Living Room][TV Room][Set Outputs]#` with the message `TV Room, Kitchen (AirPlay), Bedroom (AirPlay)` (the TV and two HomePods). Without `Living Room TV`, the TV stops playing, and only the specified HomePods play: `Kitchen (AirPlay), Bedroom (AirPlay)`. Speakers not on the list are removed, except for those that always remain in the output (the HomePod that’s playing, the Home Theater from an Apple TV).
- **Adjust the volume of a single speaker in the group**: action `#[Living Room][TV Room][Output Volume]#` with the message `Kitchen (AirPlay):25`. The Apple TV's **Volume Slider**, on the other hand, sets all its speakers to the same level, and **Volume + / -** raises or lowers them all by the same amount.
- **Grouping two HomePods without Apple TV**: The music plays from the HomePod that is currently playing; use the action `#[Office][Office (AirPlay)][Add an output]#`, then select `Bedroom (AirPlay)`. The HomePod that is currently playing always remains on its own output.

To find out where the sound is coming from, under the following condition:

- `#[Living Room][TV Room][Audio Outputs]# matches "/Kitchen/"`: The kitchen is part of the Apple TV's audio output;
- `#[Kitchen][Kitchen (AirPlay)][Play via]# == "Living Room TV"`: The HomePod in the kitchen plays audio from the Apple TV (empty when it's playing its own audio).

These two pieces of information also act as triggers: a scenario launched via **Audio Outputs** responds to changes made through Jeedom, the iPhone, or the remote control.

If a problem occurs, the command stops with a message in the scenario: unknown speaker (incorrectly named, or HomePod never connected by the daemon), HomePod connected to an Apple TV's Home Theater (it only works with that TV), or an output that cannot be removed (the HomePod itself, the Home Theater).

FAQ
===

**The daemon won't start, or nothing is being reported.**
Restart the dependencies, restart the daemon in debug mode, and check the **aTVremote_daemon** log. The startup line shows the file's date and the pyatv version, and then each device should display "Connected successfully!"

**Random / repeat do nothing.**
The source does not support them (for example, Apple Music played directly on the HomePod): the buttons are grayed out. See the “Shuffle and Repeat” section.

**My new Apple TV shows up with an unknown OS or without any commands.**
Rerun a detection after updating the plugin: models that are too new for pyatv are now recognized.

**A radio is not on the list.**
Search for it by name in **Add Radios**, by country (the search includes all radio stations), or using “All Countries.” If it’s grayed out or if the test shows AAC, it only broadcasts in that format, which the plugin cannot play. If you know the address of an MP3 stream, launch it using the **Custom Command** (`stream_file=…`).

**The radio turns itself off.**
Another sound has taken over on the HomePod (AirPlay from an iPhone, Siri, Apple Music, or an Apple TV that uses this HomePod as its audio output and is playing through it), or the radio stream has been interrupted: the **aTVremote_daemon** log shows “Stream interrupted” along with the reason.

**"Launch App" does nothing or displays an error.**
Launching the app requires pairing with Companion. If the app has been **unloaded** (via the tvOS setting “Unload Unused Apps”) or isn’t installed, Apple TV won’t open it: the command will then display an error. Reinstall the app from Apple TV, then try again.
