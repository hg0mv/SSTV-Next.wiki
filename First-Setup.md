# First Setup

## 1. Callsign

Your callsign is shown in the top right corner. It is used in the templates (`%M`), in the
FSK ID sent after your pictures and in the log.

## 2. Sound card (Audio input)

Click **Audio input** and choose the sound card connected to the radio
(on Linux `plughw:N,0` or `default`). The program works at 11025 Hz internally; the sound
card is converted automatically.

Below the device list there is a **Channel** row:

| setting | use |
|---------|-----|
| **Both** | left and right mixed to mono (default, normal for most interfaces) |
| **Left** | only the left channel |
| **Right** | only the right channel |

*Left* / *Right* are useful when two receivers are connected to the two channels of one
sound card, or when an SDR puts one frequency on its left and another on its right output.
A mono device simply gives its one channel.

Set the receive level so that the level meter in the **Tuning** panel moves well but does
not reach the top.

## 3. Radio (CAT and PTT)

Click **Radio** and set:

- **rig model** (Hamlib model number / name),
- **serial port** and **speed** (baud rate).

The program starts its own `rigctld` (Hamlib) and uses it for the frequency (shown in the
log bar), the mode (scanner) and PTT. Without CAT the program still works: choose
*none*, and key the transmitter with VOX.

## 4. Mode on the radio

SSTV is sent on SSB: **LSB on 80 m and 40 m, USB above**. If your sound card interface is
connected to the radio's data / accessory socket (for example the rear DATA jack of the
Yaesu FT-891), use the radio's **DATA** mode (FT-891: D-L / D-U). The
[scanner](SSTV-Scanner) sets this automatically.

## 5. Transmit level

Set the audio level so that the **ALC just does not move**. This is important for analog
SSTV, and essential for [digital SSTV](Digital-SSTV) (OFDM signal).

Next: [Receiving Pictures](Receiving-Pictures)