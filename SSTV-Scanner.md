# SSTV Scanner

The scanner goes round the SSTV frequencies, stays where it finds a picture (analog or
digital), and when the frequency has gone quiet after the picture, it **offers** to send.
**It never transmits by itself.**

It needs CAT control (see [First Setup](First-Setup)).

## Using it

- **Scan** button (next to QRM filter): left click starts / stops.
- **Right click** on Scan: the list of frequencies; click an entry to switch it on or off.

| frequency (MHz) | mode | default |
|-----------------|------|---------|
| 3.730 | D-L (PKTLSB) | |
| 3.735 | D-L (PKTLSB) | on |
| 7.165 | D-L (PKTLSB) | on |
| 7.171 | D-L (PKTLSB) | |
| 14.230 | D-U (PKTUSB) | on |
| 14.233 | D-U (PKTUSB) | on |
| 18.160 | D-U (PKTUSB) | |
| 21.340 | D-U (PKTUSB) | on |
| 24.975 | D-U (PKTUSB) | |
| 28.680 | D-U (PKTUSB) | on |

## What it does

1. **Listens 12 seconds** on each frequency. The button shows where it is,
   e.g. `14.230 8s`.
2. **A picture is found** (analog or digital): it stays there, the button shows
   `14.230 RX`.
3. **6 seconds after the picture**, if nothing else comes, the button shows `14.230 F1?`
   and the message line *14.230 quiet now - F1: send*. This lasts 45 seconds, then the
   scan goes on.
4. **You send** (F1 or Send): the scanner pauses on that frequency, as a QSO has most
   likely started. A click on **Scan** goes on.

Why no automatic sending? The program can only know that *you* hear nothing. The
frequency may be in use by stations you cannot hear (skip zone, the other side of a QSO),
and the antenna may not be right for every band. That is the operator's decision.

## Mode on the radio

On every frequency the radio is set to its **DATA** mode: Hamlib `PKTLSB` below 10 MHz
and `PKTUSB` above (SSTV follows the phone sideband convention: LSB on 80 / 40 m, USB
above). On the Yaesu FT-891 this is **D-L / D-U**, which uses the rear DATA jack.

## Other radios

The scanner is not FT-891 specific: it works with any radio Hamlib (rigctld) can control,
with CAT set up in the Radio dialog. It sends two commands:

- **set frequency**: practically every CAT radio can do it,
- **set mode** `PKTLSB` / `PKTUSB`: the radio's DATA mode, which every maker names
  differently (Yaesu D-L / D-U, Icom LSB-D / USB-D, Kenwood LSB-D / USB-D, Elecraft DATA).
  Hamlib knows them all by the same name.

Where it can go wrong:

- **Older radios without a DATA mode** (Hamlib does not know `PKTUSB` for them): the mode
  command fails and is ignored. The frequency changes, but the radio stays in its last
  mode, so the sideband (LSB / USB) is not switched either.
- **Audio through the microphone socket in plain USB / LSB**: here the DATA mode can even
  be harmful, as the radio then takes the audio from the rear (data) socket and nothing
  goes out.
- **No CAT, VOX only**: no scanning; the program says that CAT is needed.