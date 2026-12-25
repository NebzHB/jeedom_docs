---
layout: default
lang: en_US
title: aTVRemote Plugin - Changelog (beta)
description: Changelog for the beta version of the aTVRemote plugin
---
Unless otherwise noted, this is likely a minor update to correct spelling or ensure compatibility with Jeedom V4.x

# Changelog

## December 22, 2026 - beta
- Home Theater on an Apple TV: it is no longer lost while the Apple TV is receiving music via AirPlay from an iPhone or a Mac. Previously, its HomePods reappeared during playback (widgets, audio outputs, volume)

## December 18, 2026 - beta
- homepTalk announcements: At the end of an announcement, only actual music (or a video) that was playing beforehand resumes. An announcement or sound that was playing just before (for example, sent by another Jeedom, or a notification lasting a few seconds) no longer causes the HomePod’s music to restart
- Multiple Jeedom devices on the same HomePod: An announcement interrupted by audio from another Jeedom (or an iPhone, Mac, etc.) is replayed from the beginning as soon as the HomePod is free, for up to 30 seconds. Whatever was playing before the announcement resumes once the other one is finished, without interrupting it. A radio broadcast interrupted by an announcement from another Jeedom then resumes
- The sounds played by the plugin (announcements, radio) are named after the Jeedom, for example, “Jeedom Vacation Home”: this name appears in the widget when another Jeedom is playing the sound
- Consecutive homepTalk announcements on the same HomePod: they play one after another; the previous radio station or music track resumes only after the last announcement (no more snippets of radio or waiting time between announcements)

## December 16, 2026 - beta
- A device that is turned off, unplugged, or restarting (such as a HomePod or Apple TV update) is no longer considered abandoned if it isn't detected right away: the plugin reconnects automatically as soon as the device comes back online. Previously, you had to restart the daemon

## December 13, 2026 - beta
- homepTalk announcements sent in quick succession: the second one no longer resumes a song that was on pause when it ends
- Daemon: slightly lower priority on the machine (nice 10 instead of 19), to remain responsive when Jeedom is loaded (commands, announcements)
- Updated translations (English, German, Spanish, Italian, Portuguese)

## December 8, 2026 - beta
- Security: The daemon now only accepts requests from Jeedom, on the same machine (127.0.0.1) and using the plugin's API key. Previously, any device on the network could control it (issue a command on your Apple TV and HomePod, play an announcement, pair a device, or stop it).
- If the plugin's API key is regenerated in Jeedom, restart the daemon (a message will indicate this in the log)

## December 6, 2026 - beta
- Album art: Music streamed via AirPlay from the Music app on an iPhone, iPad, or Mac now displays its album art (the HomePod doesn't provide it—it's pulled from Apple based on the song), instead of the default image after about 20 seconds

## December 2, 2026 - beta
Internet radio (HomePod):
- Plugin configuration: new **Radios** section, where you can create **your own list of radio stations** by searching for them in the open-source Radio Browser directory—sorted by country (French-speaking stations first, then by language, then all others) and by name—and arrange them in your preferred order (drag-and-drop). Each radio station is **tested without being played** when added: the feed responds, it’s a true MP3, OGG, or FLAC format (not AAC), and data is received. Addresses, names, and logos are updated every night.
- The automatic list of the most-listened-to radio stations by country from the previous beta has been replaced: the list is empty after the update and must be configured manually
- New **Radio** command (drop-down list) for scenarios; it also accepts the name of a station
- HomePod widget: **Radios** button in the top right corner of the card (the *i* button moves to the bottom left), featuring a list of radio stations and their logos, a search bar, the currently playing station highlighted, and a button to stop it
- While listening to the radio, its logo becomes the widget's cover image
- A stream started with `stream_file` (Custom Command or radio) is no longer cut off after 10 seconds due to “no response from the device”: it plays until the **Stop button** is pressed, another radio is selected, or another sound is played on the device
- Switching radio stations while another one is playing now works (previously: “device error”)
- The radio station's name appears on the device and in the widget, instead of "Streaming with pyatv"
- **Pause** turns off the radio, just like "Stop" (the HomePod doesn't have a "Stop" button)
- While listening to the radio, **Next** / **Previous** skips to the next / previous station in the list
- Searching for radio stations: A radio station available in MP3 no longer displays its other AAC streams; a radio station available only in AAC is displayed once, then grayed out
- The "Radios" widget panel correctly displays "My Radios" without reloading the page
- Search for radio stations across the country, ignoring uppercase letters, accents, spaces, and hyphens, as well as by genre or region; the rest of the list loads as you scroll (no “More Radio Stations” button)
- Radio only on HomePods: **Radio** command and **Radios** button removed from Apple TV (when sent to an Apple TV, the radio would pause on HomePods)
- The radio plays only on the HomePod to which it is sent (not on the rest of a multiroom group, nor on the other HomePod in a stereo pair): while the radio is playing, the **Outputs** panel is locked, and output commands are disabled
- A HomePod that fails the initial audio connection (stereo pairing, standby) is retried once
- When the radio stops, the previous album cover reappears (the logo remained until the next song)
- Switching radio stations while another one is starting no longer causes a "Communication problem with the daemon" error
- The widget's playback animation remains on screen as long as the radio is playing, even when the HomePod isn't reporting its status
- The radio station's logo appears as soon as the HomePod starts playing it (previously: 5 seconds later)

homepTalk announcements:
- With the **homepTalk** plugin, announcements on HomePods go through aTVremote without any configuration—they’re faster, and music, radio, Apple TV audio, or Home Theater movies resume afterward at the same volume
- During an announcement: media type **Announcement**, and the homepTalk icon as the artwork
- With Edge-TTS, homepTalk's voice is played as it is generated: the announcement starts within one to two seconds, even for long texts
- Stereo Pair and Home Theater: The announcement refers to a single HomePod (the one leading the pair, or the one in the pair that plays the radio; a HomePod at the front of the Home Theater setup)
- Announcements on multiple HomePods: A HomePod that is slow to adjust the volume no longer lags behind the others in making announcements

Multiroom:
- HomePod **Stereo Pairs**: The pair appears as a single output; both HomePods remain checked together in the **Outputs** panels (previously, the checkbox would be unchecked), and removing one removes the pair
- A speaker that drops out of the output immediately after being added (common with a pair) is added once
- HomePod widget: a **chain** icon in the lower right corner indicates a HomePod paired in stereo, with the other HomePod shown in a tooltip
- A pair created or unpaired in the Home app is visible immediately, and both widgets in a pair display the same track
- The **IP address** displayed on the device updates as the network changes, and the plugin reconnects immediately when a device changes its address
- New dependency: **restart the dependencies** after the update (the daemon won't start until they are complete)
- A supported Apple TV or HomePod that has been detected on the network but not yet added is reported **once** in the message center (“New device detected… Run a scan in the plugin to add it”). No automatic addition

Home Theater:
- The HomePods in an Apple TV's **Home Theater** are automatically recognized and tracked in real time as they change in the Home app. The checkbox setting in the Apple TV settings has been removed
- HomePods set as the **default audio output** for an Apple TV without Home Theater (Apple TV HD, etc.) are treated as Home Theater audio (hidden widgets, Apple TV volume, “Play Through”) as soon as the Apple TV enters sleep mode

Multiroom fixes:
- Volume of a stereo pair monitored in the Outputs panel and the average volume of an Apple TV connected to it
- "Play Through" from a HomePod as the default output for an Apple TV: only when it's actually playing true sound
- HomePod Outputs Panel (paired): The other HomePod in the pair remains checked; it cannot be removed on its own
- Apple TV with a default output: the "Default Output" line and "Set Outputs" no longer restore the TV's audio
- Output and Radio Panels are updated after a plugin update, without reloading the page

Apple TV Widgets:
- Title, then artist, then album, just like on the HomePod widget; the music genre is no longer displayed
- Media type in French: The **Type Media** command now returns “Musique,” “Vidéo,” or “TV” (previously: “Music,” “Video,” “TV”); **please update your scenarios** that check for this value

Speed:
- Commands are sent faster: the check to ensure the daemon is running, performed before each command, is now virtually instantaneous

Pockets:
- Album art is also displayed when it appears after the song (Spotify or another app streamed from a phone via AirPlay)
- Spotify streamed from a phone: the song's cover art is displayed (sourced from Spotify when the device doesn't provide it)
- **Open in Spotify** link in widgets for a Spotify song, instead of the Apple Music link
- The **Open in Apple Music** link opens the store for the country selected in the plugin settings; France is the default (previously: always the U.S. store)
- Spotify Ads: Default image appears immediately (previously: a 20-second wait)

Images:
- Devices page: Second-generation HomePods (HomePod 2 and HomePod mini 2) display an image with a “2” (same images as on homepTalk), and Apple TVs display their model number below the logo (3, HD, 4K, 4K (Gen 2), 4K (Gen 3), 4K (Gen 4)). HomePod 2 devices that have already been added are recognized when the plugin is updated
- Plugin icon: a HomePod and a HomePod mini next to the Apple TV

Health Page:
- Sort and search by column
- Model name including the system version (“HomePod mini 2 (26.1),” “Apple TV 4K (3rd gen) (26.1)”)
- Equipment ID when hovering over its name

Equipment page:
- **Community** button to submit a support request on the forum

## November 29, 2026 - beta
New Python daemon, now the plugin's only daemon (restart dependencies after the update):
- A single program that maintains a connection with each device: significantly less memory and processor usage. Measurements taken on a system with 13 devices:

| | New demon | Old demon | Gain |
|---|---|---|---|
| Process | 1 | 29 | |
| Memory | ≈ 103 MB | ≈ 1.9 to 2 GB | ≈ 19× less |
| CPU usage | 0.34% | 2.40% | ≈ 7× less |
| Processor idle | 0.36% | 1.92% | ≈ 5× less |

- Lighter dependencies that are faster to install; the old daemon's files are removed during the update, and its processes are stopped
- Simplified plugin configuration: no more need to choose a daemon or use a repair button
- Apple TV 3: The demon replays the current playback without launching a new program each time
- Volume, standby status, and available functions received in real time: Jeedom no longer polls devices every minute
- Envelope retrieved by the daemon as soon as the track changes, one per device
- HomePod volume can be adjusted even when not playing
- True command errors: notification if a feature is unavailable with the current source (e.g., shuffle with Apple Music on HomePod), error if the device refuses
- Device detection by the daemon
- Pairing Apple TVs from Jeedom with a step-by-step guide (also available on mobile, with the numeric keypad open by default); no need for SSH; a single button and an overall status of “Paired / To be paired”; the Apple TV is enabled and made visible once paired
- Detection of Apple TV models that are too new for pyatv, including the new Apple TV 4K (4th gen) from 2026 (unknown OS and no commands created for it yet)
- Notification when a button is clicked while the daemon is stopped
- Apple TV: Displays an error message when an app cannot be launched (app has been uninstalled or is not installed) instead of doing nothing
- The pairing keys are removed along with the equipment
- On Apple TV, the pairings are called “Jeedom AirPlay” and “Jeedom Companion” (instead of two “Jeedom” apps)
- Apple TV: Pairing keys are always loaded upon connection (previously, an Apple TV that hadn't yet been detected or an Apple TV HD could connect without them, resulting in "app_list not supported" and an unknown standby mode), and the list of apps is sent with every connection
- **Debian 12 or later**

Apple TV widgets, featuring the same improvements as the HomePod widget, and more:
- Title, artist, and album name scroll horizontally in CSS when they're too long (also works in Safari)
- Loading animation after "Previous" or "Next" or when the device is loading, and an indicator showing when the daemon is stopped
- The position advances in real time during playback
- "Random" and "Repeat" are grayed out when the source does not support them (2 new updates: "Random" and "Repeat" are now available on Apple TV 4 and later models)
- Translated text, widget operable via keyboard and screen reader
- A widget that’s twice as tall as two HomePod widgets; the album is displayed below the title; a progress bar appears below the cover art (position and time remaining when hovering or tapping, plus in the scrolling line)
- Info panel removed (it displayed nothing more than the widget): the “i” button now becomes the Apple “Open in Apple Music” icon, which appears when the song comes from Apple Music (new iTunes ID information on Apple TV 4 and later)
- Redesigned Apps panel: it slides down from the top to just above the Menu and Home buttons (all buttons remain visible), is opaque, and displays the currently running app, a readable list of apps to launch, and a “Refresh List” button
- SVG icons that look crisp on Retina displays

Less intrusive tooltips for HomePod and Apple TV widgets: no more tooltips on obvious buttons; the ones that remain (model, shuffle/repeat unavailable, playback status, position, Apple Music) are the discreet ones from the browser.
Multiroom:
- New Info on **Audio Outputs** (HomePod, Apple TV 4, and more) and **Playback Via** (HomePod): Which devices play sound, and where does the sound come from on a HomePod?
- HomePod widget: “Playing via …” in the Info panel
- Apple TV sends its audio to HomePods: the + / - buttons and the dimmer control the volume of these HomePods (not individually, and not to the same level); the displayed volume is their average (previously, the + / - buttons did nothing)
- Home Theater (4th-generation Apple TV 4K): new **Home Theater** setting on Apple TV to pair with HomePods; they take over the volume and display “Playing via” when playing audio
- Volume level when the daemon starts: "Over 50" is displayed incorrectly on an Apple TV, and "0" is displayed on the HomePods in a home theater system
- **Outputs** panel in the Apple TV and HomePod widgets: select the HomePods that will play audio (checkbox) and adjust the volume for each one; **Add Output**, **Remove Output**, **Set Outputs**, and **Output Volume** commands for scenarios
- A HomePod that receives audio from another device controls that device's output via its Outputs panel; the HomePod itself and the Home Theater system always remain in the output; the HomePods in a Home Theater system are reserved for their Apple TV
- Home Theater Setup: Saved only when all 4 HomePods are checked (or none); their widgets are hidden and their "Visible" checkbox is locked as long as they are part of the setup

Widgets:
- HomePod progress bar: hover position updated in real time
- Info Panels (HomePod) and Apps (Apple TV): no more bounce effect when opening; the Info Panel now closes only with the X button (text is selectable)
- Mouse pointer hovers only over clickable elements; no more scroll bar in the Info panel in Firefox
- Special characters (apostrophes, etc.) displayed correctly in titles; Apple TV volume centered between + and -

- Updated documentation

## November 27, 2026 - beta
Major work on the widgets, especially the HomePod widget:
- Mobile: The mobile widget now uses the same one as the Dashboard (it wasn't displaying anything anymore)
- Clean blurred background on iPhone/iPad: no more sharp edges when loading or switching songs
- Safari no longer caches widget styles after an update
- Touchscreen: No more "stuck" grayed-out buttons after a tap; the "previous" and "next" buttons remain grayed out until the song changes
- New Info panel (i button): blurred album cover in the background, title/artist/album on a single line with scrolling if the text is too long (the scrolling option now also works in Safari)
- Next to the cover: loading animation after "previous" or "next" or when the device is loading (maximum 20 seconds), and an indicator when the app is closed
- Progress bar below the cover and in the Info panel (on hover: position, duration, percentage, and time remaining)
- SVG icons that look crisp on Retina displays
- Widget text translated (English, German, Spanish, Italian, Portuguese) and widget usable with a keyboard and a screen reader
- "Shuffle" and "Repeat" are grayed out when the source does not support them (e.g., Apple Music played directly on the HomePod), with two new pieces of information: "Shuffle available" / "Repeat available"
- "Open in Apple Music" link in the Info pane when the song comes from Apple Music (new iTunes ID info)
- Default black theme if the configured theme no longer exists
- Household: Old mobile templates, unused images, and code removed
- Updates to translations and the Axios dependency

## 11-11-2026
- Removing artwork from backups, resulting in significant space savings

## 30-10-2026
- There have been plenty of updates since 2024, but today's update adds support for the new HomePod Mini 2 models released today—and it even handles their new colors :)

## 05-11-2024
- Update to the pyatv library

## 06-10-2024
- Force a reinstallation of the venv to fix the chacha issue
- Removed a warning in PHP 8

## 12-09-2024
- Migration to Node.js 20

## September 10, 2024 - beta
- Update to allow updates in Debian > 12.0

## August 29, 2024 - beta
- Jeedom 4.4 Required
- Debian 11 Required

## August 12, 2024 - beta
- Translations and updates to translations in English, German, Spanish, Italian, and Portuguese

## July 3, 2024 - beta
- Exclude venv from the backup
- Added a note in the market that Debian Buster (10) is no longer supported

## April 5, 2024 - beta
- Fix for version 4.4 on the widget

## September 14, 2023 - beta
- IMPORTANT: NODEJS 18 UPDATE SCHEDULED FOR SEPTEMBER 30: Do not perform this update before that date if you have other NodeJS plugins. All plugins are scheduled to migrate on September 30, but if you update before then, there is a risk that they will no longer work by that time!!!

## June 2, 2023 - beta
- Install the wheel update before installing the plugin
- Omissions in previous changelogs: new version of the library for real-time volume support

## February 3, 2023 - beta
- Added support for HomePod 2 :)

## August 16, 2022 - beta

- 321 updates—too many to list here. It's a beta, so there you go...

## July 8, 2022 - beta
- Important update (yes, I know it's been a while) :)
- Compatible only with Apple TV 4 and later (I no longer have the Apple TV 3, so I can't verify it, and it's not a priority!)
- Compatible only with Jeedom 4.2 and later
- Compatible only with Debian Buster and later (10+)
- You MUST remove your existing Apple TVs and start over!
- You MUST reinstall your dependencies
- The mode of operation has changed; you now need to perform two pairings (only one if using an Apple TV 3) of the Apple TV via SSH (one for AirPlay and the other for advanced commands—true power-off rather than a key combination, plus the ability to launch certain apps later) (The command to enter is visible in the device settings; copy and paste it into SSH, then a code will appear on your Apple TV—enter it into the command prompt, and then copy the long string displayed after “You may now use these credentials:” and paste it into the device settings, then save.)
- **No need to report whether this or that works or doesn't work. We're already aware of everything that isn't working. But this version is just to give you the bare minimum you need to get by.**
- On aTV4 and later: Create “Launch App xxxxx” commands that let you launch the apps in question on Apple TV (Companion pairing required!)

## June 1, 2022 - beta
- uses Node.js 16

## May 21, 2020 - beta
Project completely redesigned!!
- New widget! (Thanks to @Wators)
- Quasi-real-time daemon on aTV4+
- Panel (Thanks to @Wators)
- Lots of little updates here and there, and overall stabilization (Thanks to @Wators)

Known bugs:
- The Repeat function is experiencing issues; if set to OFF, playback stops.
- The repeat statuses do not match the actual statuses (discrepancy).

## April 19, 2020 - beta

- Revisited with @Wators


## August 23, 2018 - beta

- Initialization

