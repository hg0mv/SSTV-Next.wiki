# Troubleshooting and FAQ

## Nothing is received

- Check **Audio input**: the right sound card, and the level meter in the Tuning panel
  must move.
- Check the **Channel** setting: if your interface uses only one channel, *Both* is the
  safe choice; *Left* or *Right* only when you really want one of them.
- The radio must be on the right sideband: **LSB on 80 / 40 m, USB above**.
- **RX mode** should be *Auto (all modes)* unless you want a fixed mode.

## Every station's picture shows a large slant / clock error

If all stations seem to have about the same error (for example +1900 ppm), it is your own
sound card. After 5 good receptions the program learns it and shows the senders' real
clock. Switch on **Clock fix** so that your own pictures go out straight.
See [Signal Report and Sound Card Clock](Signal-Report-and-Sound-Card-Clock).

## My pictures are slanted at the other stations

Your sound card's clock is off. Use **Clock fix**, or ask the other station to send you a
reply with the `%Q` / `%K` report: it shows your clock error.

## The scanner changes the frequency, but not the mode

Your radio (or its Hamlib driver) may not have a DATA mode. The frequency still changes,
but the sideband is not switched. See [SSTV Scanner → Other radios](SSTV-Scanner#other-radios).

## Nothing goes out when sending after a scan

If your audio goes to the **microphone socket** in plain USB / LSB, the DATA mode set by
the scanner makes the radio take its audio from the rear data socket. Use plain USB / LSB
without the scanner, or connect the interface to the data socket.

## Digital pictures are not decoded / have missing segments

- Keep the **ALC low** on the sending side.
- Use a more robust setting (**E / 4-QAM / High**) with poor propagation.
- Ask for the missing segments with **Ask repeat**, or use Reed-Solomon protection
  (**RS1** ... **RS4**).

## JPEG 2000 pictures are saved but not shown

On Linux install `libopenjp2-7`. On Windows `openjp2.dll` must be next to
`sstv_next.exe` (it is in the zip).

## Where are my files?

| what | Linux | Windows |
|------|-------|---------|
| settings | `~/.config/sstvnext/config` | `%USERPROFILE%\.config\sstvnext\config` |
| templates | `~/.config/sstvnext/templates` | `%USERPROFILE%\.config\sstvnext\templates` |
| received pictures | `~/sstv/rx` | `%USERPROFILE%\sstv\rx` |
| digital files | `~/sstv/rx/digital` | `%USERPROFILE%\sstv\rx\digital` |
| pictures to send | `~/sstv/tx` | `%USERPROFILE%\sstv\tx` |
| log | `~/digipan_log.adi` | `%USERPROFILE%\digipan_log.adi` |

## Can SSTV Next run together with DigiPan Next?

Yes. It runs its own rigctld on port 14533, so the two programs do not disturb each other.

## Reporting a problem

Open an [issue](https://github.com/hg0mv/SSTV-Next/issues). A WAV recording of the signal
(`sstv_next` can't decode it, `sstv_dec recording.wav` neither) helps the most.