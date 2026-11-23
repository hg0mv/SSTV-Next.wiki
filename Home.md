# SSTV Next Wiki

**SSTV Next** is a free, standalone SSTV transceiver for **Linux and Windows**. It receives
and sends all 25 common analog SSTV modes and **digital SSTV (HamDRM)**, compatible with
EasyPal and QSSTV. Rig control goes through Hamlib, and contacts are written to an ADIF log.

![Main window](https://raw.githubusercontent.com/hg0mv/SSTV-Next/main/sstv_next_main_window.png)

## What makes it different

- **Weak-signal reception**: pictures start and keep going down to about 0 dB SNR
  (in 2.5 kHz bandwidth). If you can hear it, it starts.
- **Combining repeated pictures**: when the same picture is received several times
  (ISS events, SSTV nets), the copies are aligned and merged into one cleaner picture.
- **Signal report**: every received picture carries its SNR, mistuning and the sender's
  sound card clock error, and you can quote them in your reply.
- **Own sound card clock**: the program learns your sound card's clock error and can
  correct your transmission, so others receive straight pictures.
- **SSTV scanner**: goes round the SSTV frequencies, stops where a picture is coming in,
  and offers to send when the frequency is quiet. It never transmits by itself.
- **Analog and digital together**: both decoders run side by side, nothing to switch.

## Pages

**Getting started**
- [Installation](Installation)
- [First Setup](First-Setup): sound card, radio (CAT), callsign

**Using the program**
- [Receiving Pictures](Receiving-Pictures)
- [Sending Pictures](Sending-Pictures)
- [Templates and Macros](Templates-and-Macros)
- [Digital SSTV (HamDRM)](Digital-SSTV)
- [SSTV Scanner](SSTV-Scanner)
- [Signal Report and Sound Card Clock](Signal-Report-and-Sound-Card-Clock)
- [Combining Repeated Pictures](Combining-Repeated-Pictures)

**Reference**
- [Supported Modes](Supported-Modes)
- [Command Line Tools](Command-Line-Tools)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)

## Links

- Downloads: [Releases](https://github.com/hg0mv/SSTV-Next/releases)
- Bug reports and feature requests: [Issues](https://github.com/hg0mv/SSTV-Next/issues)
- Support the development: [ko-fi.com/hg0mv](https://ko-fi.com/hg0mv)

SSTV Next is free software under the GNU GPL v3.