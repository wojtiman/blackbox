# Blackbox

SDI recorder for the on-set editor. It rolls when the camera rolls and stops when the camera stops.

**[Download the latest version](https://github.com/wojtiman/blackbox/releases/latest)** · [About the app](https://marcinwojciechowski.com/blackbox/)

- **Trigger**: the color of the STBY/REC dot in the camera overlay, a new clip name in ARRI metadata, or manual. Configurable pre-roll and post-roll
- **Files**: ProRes 422 Proxy, LT, 422 or HQ in .mov, with a timecode track and SDI audio (channels 1–2), named after the camera clip
- **Metadata**: lens, focal length, iris and focus from ALEXA 35 SDI output, plus slate, rating, markers and notes
- **Edit**: markers and In/Out ranges are written into the file and show up in Premiere Pro
- **Report**: PDF and CSV for each shoot day

## Requirements

- macOS 14 or later on a Mac with Apple silicon
- Blackmagic UltraStudio HD Mini and Desktop Video 16.6 or later. Other DeckLink devices haven't been tested
- An HD-SDI signal up to 1080p with the camera overlay on. Take it straight from the camera or the wireless receiver. Video assist systems can strip timecode and metadata

## Tested with

- ALEXA 35 over Teradek: automatic start and stop, clip names, timecode and lens metadata, 1080p25
- Sony Venice: the REC dot position and color. Clip names and lens metadata aren't read

Blackbox makes reference recordings for the edit. It doesn't replace the camera original.

## Install

Open the DMG and drag Blackbox to Applications. The app is signed and notarized by Apple. It checks this page for new versions, and installs them only when you click and nothing is being recorded.

ARRI, Sony, Teradek, Blackmagic Design and Adobe are trademarks of their owners. Blackbox isn't affiliated with them.
