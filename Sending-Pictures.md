# Sending Pictures

## Choosing the picture

Put your pictures (PNG, JPEG, BMP or PPM) in `~/sstv/tx`. In the **Transmit** panel:

- `<` `>` (or the arrow keys) choose the background picture,
- **Rescan** re-reads the folder,
- the picture is cropped to the size of the mode, from the centre.

## Mode and template

- **Mode**: click for the next mode, right click or mouse wheel for the previous one. The
  expected transmission time is shown next to it. After the 25 analog modes comes
  **Digital DRM** (see [Digital SSTV](Digital-SSTV)).
- **Templ**: the template drawn on top of the picture (callsigns, report, time ...).
  **Edit** opens the template editor; see [Templates and Macros](Templates-and-Macros).

## Sending

- **Send** or **F1** starts the transmission,
- **Esc** stops it.

PTT is keyed through CAT (Hamlib) or by VOX. The receiver is muted while transmitting.

## FSK ID

With **FSK ID on** (default) your callsign is sent in FSK right after the picture
(about 2 seconds, MMSSTV / QSSTV compatible), so the other station's program can fill it
into its log automatically. The button switches it off.

## Clock fix

The **Clock** button next to FSK ID corrects your transmission for your sound card's
clock error, so other stations receive straight pictures at the right speed.
See [Signal Report and Sound Card Clock](Signal-Report-and-Sound-Card-Clock).

## Replying with a signal report

Choose the **Report** template (or use `%Q` in your own): it writes the measured SNR,
mistuning and clock error of the last received picture on your reply, for example
*SNR 5dB QRG +39Hz CLK +117ppm*. If you open a picture from the gallery, the report of
*that* picture is used.