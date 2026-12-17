# Direct Tuner Suite

Free over-the-air TV on Windows, from the tuners on your network: live TV, a DVR and a TV guide,
with no subscription and no server software to piece together. One Windows setup installs everything.

## Download

Get **DirectTuner-Suite-1.1.0.exe** from the [latest release](https://github.com/ferrellsl/Direct-Tuner-Suite/releases/latest).
It runs on 64-bit Windows 10 and 11. If you have a GTMEDIA X1, download the X1 app from the same release.

## Tuners

Use any of these, on their own or in any combination. Every tuner joins one pool, so a channel that two
tuners receive can play or record from either, and a recording moves to another tuner if the first
one stops.

| Tuner | Channels | How it joins |
|---|---|---|
| **SiliconDust HDHomeRun** antenna models | ATSC 1.0, and ATSC 3.0 on 4K models | Found on the network; nothing to install |
| **GTMEDIA HDTV Converter X1** | ATSC 3.0 | The GT Media Tuner app on the X1 makes it a network tuner (download in each release) |
| **ADTH NEXTGEN TV Box** | ATSC 1.0 and 3.0 | GT Media Tuner on the Windows PC makes it a network tuner |
| **GTMEDIA HDTV Mate USB stick** | ATSC 1.0 and 3.0 | Plugged into the Windows PC; GT Media Tuner makes it a network tuner |

ATSC 3.0 audio is often AC-4, which many players can't play. Direct Tuner TV, the player in this suite, can.

**Only these four kinds of tuner work.** USB or PCIe tuners that use a Windows BDA driver (Hauppauge,
AVerMedia and similar ATSC 1.0 sticks and cards), CableCARD and cable tuners (including the HDHomeRun
PRIME and Ceton cards), and other network tuners won't work. The suite is for antenna TV only. **If you have any other tuner,
don't install the suite:** keep using NextPVR, or whatever back-end you use now.

## What it installs

On **one Windows PC**, the one that stays on 24/7 as your server/DVR recorder and home for your EPG guide:

- **Direct Tuner Recorder:** records with the
  player closed, and shares its timers, recordings and tuners with every Direct Tuner TV in the house.
- **[OneGuide](https://github.com/ferrellsl/OneGuide):** builds the TV guide every day, from Gracenote
  (free account) or TVTV.us (just a ZIP code).
- **GT Media Tuner:** puts an ADTH box or an HDTV Mate stick on the network, if you have one, with a
  status page that shows every tuner and scans for channels.
- **[Direct Tuner TV](https://github.com/ferrellsl/kodi-ac4)**, a player based on Kodi 21.3, with
  Direct Tuner PVR built in and turned on, if you also
  want to watch TV on this PC. The DVR doesn't need it: the recorder records with the player closed, so a PC
  that's only your DVR server can skip it. It installs beside Kodi and doesn't change it, and setup can copy your Kodi settings
  into it.

On **every other TV, phone or PC:** install [Direct Tuner TV](https://github.com/ferrellsl/kodi-ac4/releases/latest)
for Windows, Android, Fire TV or Linux. It finds the recorder by itself.

**Watch with Direct Tuner TV, not another Kodi.** Direct Tuner PVR, the add-on that talks to the
recorder, comes built into Direct Tuner TV and is turned on when you install it. Another Kodi doesn't
have it, so it doesn't see the suite's tuners, guide, timers or recordings, even on the same PC.

**Keeping a Kodi-AC4 from an earlier release?** If you've customized it (a skin like Estuary MOD V2, for
example), you can keep it: download `pvr.directtuner-21.3.2.zip` from the
[latest release](https://github.com/ferrellsl/Direct-Tuner-Suite/releases/latest), and in Kodi go to
**Settings** > **Add-ons** > **Install from zip file** (turn on **Unknown sources** if Kodi asks). Then
check that **Direct Tuner PVR** is enabled under **Add-ons** > **My add-ons** > **PVR clients**. The zip
is for Kodi 21 on 64-bit Windows. A regular Kodi from kodi.tv can use it too, but it can't play ATSC 3.0
sound.

On **each GTMEDIA X1:** install the GT Media Tuner app from the release and open it once. This turns
the X1 into a network tuner for the recorder, and makes the X1's own player let go of the tuner when it's
done. It isn't needed for any other device.

## Setting up

1. **The server PC.** Run the suite's setup on the PC that stays on. It looks for your tuners, asks
   which guide service to use, and installs only what you need. Have your Gracenote login or your ZIP
   code ready.
   - **HDTV Mate stick:** plug it in before you run setup. Setup also asks for GTMEDIA's HDTV Player
     app file for Android (`.xapk`, `.apks` or `.apk`): the stick needs firmware that's GTMEDIA's, so
     setup copies it out of that file instead of including it.
   - **ADTH box:** first, on the box, turn on **Settings** > **About** > **Beta version** and install the
     update from **Check for updates**, then turn on **Settings** > **Network Tuner Function**.
2. **Each X1.** GTMEDIA's own player on the X1 can't share its tuner over the network, so Direct Tuner
   can't find the X1 until you install our GT Media Tuner app on it:
   1. **Turn on the X1's network debugging.** On the home screen, type **9 5 2 1** on the remote's
      number keys. The X1 shows **Open Adb Debug**. (If it shows **Close Adb Debug**, it was already
      on: type 9 5 2 1 again.) It stays on after a restart. The app uses this connection only to make
      GTMEDIA's player let go of the tuner.
   2. **Copy the app to a USB flash drive.** On a PC, download the **GTMediaTuner-X1** `.apk` file from
      the [latest release](https://github.com/ferrellsl/Direct-Tuner-Suite/releases/latest) and copy
      it onto a USB flash drive.
   3. **Install it.** Plug the flash drive into the X1's USB port. Open the **FileBrowser** app from the
      X1's app list, open the flash drive, press **OK** twice on the `.apk` file, and choose
      **Install**. (If the X1 asks whether to allow apps from this source, allow it.) Remove the flash
      drive when it's done.
   4. **Open GT Media Tuner once.** It scans for channels, and from then on it starts by itself
      whenever the X1 starts. The recorder finds the X1 within about an hour (restart the server PC to
      have it found right away).

   To update the app later, install the newer `.apk` the same way; its settings and channels are kept.
   If you already use ADB, you can install it from a PC instead: `adb connect <X1 address>:5555`, then
   `adb install GTMediaTuner-X1-<version>.apk`.
3. **Every other TV, phone or PC.** Install [Direct Tuner TV](https://github.com/ferrellsl/kodi-ac4/releases/latest).
   It finds the recorder by itself, and **TV** has the channels and guide. (If **TV** is empty, check that
   Direct Tuner is on, under **Add-ons** > **My add-ons** > **PVR clients** > **Direct Tuner PVR**.)

## Scanning for new channels

Scan again after you move or change the antenna, when a station moves or a new one goes on the air, or
any time you just want to check for new channels.

**If you have an ADTH box or an HDTV Mate stick,** setup installed GT Media Tuner on the server PC,
with a page for all your tuners:

1. On the server PC, open **Start** > **GT Media Tuner** > **Scan for channels (your tuners)**. From a
   phone or another PC, open `http://<the server PC's address>:5004/` instead.
2. The page lists every tuner on your network. Press **Scan all**, or **Scan for channels** on one
   tuner. A scan takes a few minutes and replaces that tuner's channel list; anyone watching through
   that tuner may be interrupted.
3. **ADTH box:** its channels come from the box's own scan. Run **Settings** > **Auto Scan** on the box
   first, then press **Read the box's channel list** on the page.

**If you have only HDHomeRun tuners and X1s,** setup skips GT Media Tuner on the PC, so there is no
**Start** menu entry for it. Scan on each tuner instead:

- **GTMEDIA X1:** open the GT Media Tuner app on the X1 and press **Scan channels**.
- **HDHomeRun:** use its own channel scan, in the HDHomeRun app or on its web page.

The player and the recorder pick up the new channel lists by themselves within about an hour (restart
Direct Tuner Recorder to use them right away). The TV guide adds new channels at its next daily update,
or straight away with **Start** > **Direct Tuner** > **Update the TV guide now**.

## Tips

- **ATSC 3.0 channels are numbered 100 higher** than the station's ATSC 1.0 channel: the ATSC 3.0
  version of 6.1 is **106.1**. When more than one tuner has a channel, it's listed once and played or
  recorded on whichever tuner is free; if one is busy or has no signal, the next one is tried.

- **Put all your tuners on the same antenna,** with a splitter (an amplified one if the signal is weak).
  A tuner on a weaker antenna is the one that shows "No signal" when the pool picks it. Every split
  costs signal: a stick that got nothing from a 4-way splitter played ATSC 3.0 fine from a
  distribution amplifier.
- **Encrypted (DRM) channels can't be played or recorded with the suite.** They're listed in the channel
  list and guide with (DRM) after the name. To watch or record them, use the app that came with your
  tuner (the HDHomeRun app, GTMEDIA's HDTV Player, or the ADTH box's own TV app). If a station adds or
  drops encryption, scan for channels on that tuner again and the recorder picks up the change within an
  hour.
- **Decide which EPG guide service you want to use before installing.** Gracenote will give you the most
  comprehensive guide including extended metadata and images but requires you to set up a free account with
  a user ID and a password.  Use TvTv.us for a basic EPG that only requires you to enter your zip code for
  the correct channel lineup.

## Questions and problems

Please [open an issue](https://github.com/ferrellsl/Direct-Tuner-Suite/issues).

## Licenses and source code

Each part keeps its own license; setup installs the license texts with it. Direct Tuner TV is based on Kodi
and is under the GPL. For at least three years after a release, we will give anyone who asks a complete copy of
the source code for its GPL and LGPL parts, for no more than the cost of sending it: please
[open an issue](https://github.com/ferrellsl/Direct-Tuner-Suite/issues).

Not affiliated with or endorsed by SiliconDust, GTMEDIA or the Kodi Foundation. HDHomeRun is a trademark of
SiliconDust. Kodi is a trademark of the Kodi Foundation.
