# Signal Report and Sound Card Clock

## What is measured

For every analog picture the program measures, on the sync pulses of every line:

| value | meaning |
|-------|---------|
| **SNR** | signal-to-noise ratio in 2.5 kHz bandwidth (as in WSJT-X and fldigi), so it can be below 0 dB |
| **offset** | mistuning in Hz |
| **clock** | the sender's sound card clock error in ppm |

They are shown below the live picture, in the gallery (SNR on each thumbnail) and when you
view a saved picture. They are stored inside the PNG file (text chunk `SSTVNext`), together
with the mode, the time, the lines received and the sender's callsign from the FSK ID.

## Quoting them in your reply

Use the macros `%S` (SNR), `%O` (offset), `%K` (clock) or `%Q` (all three in one line)
in a template, or simply choose the **Report** template. The reply shows, for example:

    SNR 5dB  QRG +39Hz  CLK +117ppm

A slanted picture almost always means a clock error in the sender's sound card. With the
report the other station learns exactly how much.

## Your own sound card clock

The slant of a received picture is the sender's clock error **plus yours**. If every
station seems to have about the same large error (for example +1900 ppm), it is your own
sound card.

SSTV Next learns your clock error by itself:

- every good reception (at least half of the picture, 60 % of the syncs seen, SNR 6 dB or
  more) adds its measured slant to a list,
- the median of the last 16 is taken as your own clock error (most stations are close to
  right, so what all of them seem to have is yours),
- after **5 pictures** the status line shows **clock** (the sender's own error, yours taken
  off) instead of **slant**, and the reports use the corrected value.

## Clock fix: correcting your transmission

If your sound card's clock is off, your pictures are slanted at the other stations too.
The **Clock** button next to FSK ID:

| button | meaning |
|--------|---------|
| `Clock: 3/5 pics` | still measuring |
| `Clock off +1926` | measured (+1926 ppm), correction off |
| `Clock fix +1926` | your transmission is corrected by the measured value |

Left click switches the correction on or off. Right click forgets the measurements (for
example after changing the sound card). The correction applies to analog and digital
transmissions.

It assumes that the same sound card (the same clock) is used for receiving and
transmitting. If your input and output are different devices, leave Clock fix off.