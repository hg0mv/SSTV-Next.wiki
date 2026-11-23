# Receiving Pictures

Reception is **automatic**. Analog and digital decoders run side by side; there is nothing
to switch.

## How a picture starts

- **From the VIS header**: the mode is read from the VIS code at the start of the picture.
- **Without VIS**: if the VIS was missed (weak signal, QSB, or you tuned in during a
  picture), the mode is found from the timing of the sync pulses after about 10 lines.
  The mistuning is measured from the sync pulses too.
- **QRM on the header**: if voice partly covers the VIS, the program still finds the start
  of the picture and decides the mode from the sync pulses of the first seconds
  ("VIS damaged by QRM ..."). A VIS that looks correct is also checked against the sync
  pulses; if two bits flipped, the right mode is used.

The VIS header and the sync pulses are detected not only with the FM discriminator but
also with narrow-band (matched) filters. This is why reception starts and holds down to
about **0 dB SNR** (2.5 kHz bandwidth), well below where the picture becomes readable.

## During reception

The picture is drawn line by line and the **slant is corrected on the fly**. Below the
picture you see the mode, the lines received, the SNR, the clock (or slant) and the
mistuning.

The picture is saved as PNG in `~/sstv/rx`. If the signal is lost for 8 seconds, or a new
VIS arrives (another station starts), the part received so far is saved with `_part` at
the end of the name.

## Controls

| control | function |
|---------|----------|
| **RX mode** | *Auto (all modes)* by default; a fixed mode can be chosen (click: next, right click / wheel: previous) |
| **Save now** | closes and saves the picture being received |
| **QRM filter** | replaces the coloured specks caused by voice QRM from the neighbouring lines; thin lines and text are kept. On by default |
| **Tuning** | tune the 1900 Hz leader of the VIS header onto the yellow line |
| **Scan** | the [SSTV scanner](SSTV-Scanner) |

## Gallery

Received pictures appear in the gallery on the right. Each thumbnail shows the SNR;
combined pictures show `2x`, `3x` ... (see [Combining Repeated Pictures](Combining-Repeated-Pictures)).

Click a picture to view it large; **Live** goes back to the live reception. Below a viewed
picture you see its reception data: the sender's callsign (from the FSK ID), SNR,
mistuning, clock error and lines. These are stored inside the PNG file, so they stay with
the picture.

## FSK ID

After a picture the program listens for the **FSK ID** (the sender's callsign, MMSSTV /
QSSTV standard, 2100/1900 Hz). Digital stations send their callsign in the signal itself.
The callsign is shown ("FSK ID: HA5XYZ") and, if the **Call** field of the log is empty,
filled in, and the QSO time starts. A callsign you already typed is never overwritten.
FSK ID decoding works down to about 8 dB SNR and ±100 Hz mistuning.

## Log

The log bar at the bottom: **Call**, RST (S / R, 595 by default), **MHz** (read from the
radio) → **Log QSO**. It writes an ADIF file (by default `~/digipan_log.adi`, shared with
DigiPan Next) with MODE=SSTV and the exact SSTV mode in the COMMENT field.