# Installation

## Ubuntu 24.04 – install from the PPA (recommended)

    sudo add-apt-repository ppa:hg0mv74/sstv-next
    sudo apt update
    sudo apt install sstv-next

The package contains the program with its menu entry, the command line tools
(`sstv_dec`, `sstv_enc`, `sstv_combine`, `drm_dec`, `drm_enc`) and their man pages.
Hamlib's `rigctld` is installed with it for CAT control. Updates come with the
normal system updates.

Start SSTV Next from the application menu, or with `sstv_next` in a terminal.
Remove it with `sudo apt remove sstv-next`.

PPA page: https://launchpad.net/~hg0mv74/+archive/ubuntu/sstv-next

## Windows

1. Download `SSTVNext-<version>-win64.zip` from the
   [Releases](https://github.com/hg0mv/SSTV-Next/releases) page.
2. Unpack it to any folder (for example `C:\SSTVNext`). No installer is needed.
3. Run `sstv_next.exe`.

Requirements: Windows 10 or 11, 64-bit. Hamlib (for rig control), OpenJPEG (for JPEG 2000
pictures) and fallback fonts are included in the zip.

The program is not digitally signed, so Windows SmartScreen may warn on the first start
(*More info → Run anyway*).

Your settings are stored in `%USERPROFILE%\.config\sstvnext`, received pictures in
`%USERPROFILE%\sstv\rx`, and pictures to send in `%USERPROFILE%\sstv\tx`.

## Linux (from source)

Install the build dependencies (Debian / Ubuntu package names):

    sudo apt install build-essential libx11-dev libasound2-dev

Optional, but recommended:

    sudo apt install libhamlib-utils   # rig control (rigctld)
    sudo apt install libopenjp2-7      # JPEG 2000 pictures (usually installed already)

Build:

    git clone https://github.com/hg0mv/SSTV-Next.git
    cd SSTV-Next
    make
    ./sstv_next

The build gives six programs: the transceiver `sstv_next` and the
[command line tools](Command-Line-Tools).

Fonts are taken from `/usr/share/fonts` (Ubuntu, DejaVu or Liberation). Another user
interface font can be set with `SSTV_UI_FONT=/path/to/font.ttf`.

Settings: `~/.config/sstvnext/config`, received pictures: `~/sstv/rx`, pictures to send:
`~/sstv/tx`.

## Coming from DigiPan Next

SSTV Next shares code with DigiPan Next (BPSK31) by the same author. On the first start it
takes over the callsign and rig settings from DigiPan Next, and by default it writes the
same ADIF log file (`~/digipan_log.adi`). It runs its own rigctld on port 14533, so the two
programs can run at the same time.

Next: [First Setup](First-Setup)