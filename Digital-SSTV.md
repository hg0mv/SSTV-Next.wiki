# Digital SSTV (HamDRM)

The digital SSTV mode used by EasyPal, QSSTV and WinDRM. SSTV Next has its own
implementation from the DRM standard; its signal is bit-identical to QSSTV's.

## Receiving

Reception is automatic and runs in parallel with the analog decoder. When a digital signal
is found:

- a `DIGITAL` badge, the mode (A/B/E, QAM, protection, bandwidth) and the sender's
  callsign are shown,
- below the picture: the segments received, the SNR and the frequency offset,
- the picture builds up during reception (JPEG).

Mistuning up to ±150 Hz, sound card clock errors of several hundred ppm and HF fading
(multipath) are handled. The file is saved as it was sent in `~/sstv/rx/digital`, and the
picture as PNG in the gallery. If the signal goes and segments are missing, the part
received is saved with `_part`.

JPEG 2000 pictures (QSSTV's default) are shown using the OpenJPEG library (included in the
Windows package; on Linux `libopenjp2-7`). Without it the file is still saved.

## Sending

Choose **Digital DRM** with the **Mode** button (after the analog modes). Two extra rows
appear:

**DRM row** (click: next value, right click / wheel: previous)

| setting | values |
|---------|--------|
| robustness mode | **A** good signals, **B** general, **E** weak / fading signals |
| modulation | **4-QAM**, **16-QAM**, **64-QAM** |
| protection | **High**, **Norm** |
| bandwidth | **2.3k**, **2.5k** |

**Pic row**

- picture size: 320x240 ... 800x600,
- JPEG size limit: 6 ... 64 kB (the best JPEG quality that fits is chosen),
- **RS**: Reed-Solomon protection, see below.

The label next to Mode shows the expected transmission time and the real file size.
Templates are drawn on the picture just as in analog mode. Esc stops the transmission.

**Tips**

- The most common setting: **B / 16-QAM / Norm / 2.5k**.
- Poor propagation: **E / 4-QAM / High**.
- Keep the **ALC low**: set the level so that the ALC just does not move. OFDM signals are
  very sensitive to overdriving.

## Reed-Solomon protection (RS1 ... RS4)

With RS the file is longer, but the receiver can rebuild the whole picture even if some
segments were lost:

| setting | file longer by | segments that may be lost |
|---------|----------------|---------------------------|
| RS1 | +14 % | about 1/8 |
| RS2 | +33 % | about 1/4 |
| RS3 | +60 % | about 3/8 |
| RS4 | +100 % | up to half |

`.rs1` ... `.rs4` files from QSSTV and EasyPal are received as well.

## Repeat requests (BSR)

As in EasyPal and QSSTV:

- **Asking**: if segments of a received picture are missing, an **Ask repeat** button
  appears below the picture. It sends the list of missing segments (`bsr.bin`) with the
  current DRM settings. When the sender answers, the missing parts are added to the
  picture.
- **Answering**: when someone asks for missing parts of *your* picture, the message line
  shows "BSR from ..." and a **Fix N** button replaces **Rescan** (N = segments asked for).
  It resends only those segments, with the original settings. The last 6 pictures you sent
  are remembered until the program is closed.