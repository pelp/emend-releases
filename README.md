# Emend

Emend turns a Raspberry Pi or a Linux PC with a sound card into an audio
processor for your speakers, set up from the browser: routing, EQ, crossovers,
speaker levels, delays and limiters. **Emend Studio** measures the room with a
microphone and corrects levels, timing and response from it.

This page takes you from a fresh machine to Emend running and correcting a
room. The releases are at
[emend-releases](https://github.com/pelp/emend-releases/releases).

## What you need

- **A computer for the DSP**, running Debian 12/13, Ubuntu 22.04/24.04 or
  Raspberry Pi OS Lite. Any Raspberry Pi from the Pi 2 up works, and so
  does any Linux PC. A Pi 4 or 5 has room for the heavier features, such as
  FIR room correction and many channels. A Pi 2 is enough for a two-channel
  setup. The Pi 1 and the first Zero (ARMv6) aren't supported.
- **A sound card** for the speakers: a USB audio interface, a Pi HAT such as
  the HiFiBerry DAC8x, or a PC's own card. Emend lists whatever ALSA sees. A
  card with more outputs lets you split speakers into subwoofer and tops.
- **A measurement microphone** for Studio, such as a UMIK-1, plugged into the
  computer you open the UI on (a laptop is easiest), not into the DSP.

## Install

Each [release](https://github.com/pelp/emend-releases/releases/latest) has a
bundle per kind of machine:

| Bundle | For | `dpkg --print-architecture` |
| --- | --- | --- |
| `emend-<version>-armv7.tar.gz` | 32-bit Raspberry Pi OS on a Pi 2 or newer | `armhf` |
| `emend-<version>-arm64.tar.gz` | 64-bit Raspberry Pi OS or arm64 Linux | `arm64` |
| `emend-<version>-x86_64.tar.gz` | A PC | `amd64` |

If you pick the wrong one, the setup says which it needs. Log in to the
machine as the user Emend should run as (not root), copy the link to the
bundle from the release's page, and run:

```sh
wget <the link>
tar xf emend-*.tar.gz
cd emend-*/
deploy/emend-setup.py --check   # shows what it would change
deploy/emend-setup.py           # does it
```

The setup installs a few packages and a small web server, then the engine and
the UI. It asks for your sudo password for the system parts. When it says a
reboot is needed, reboot. You can delete the bundle and its folder afterwards.
Running the setup again is safe, because it changes only what differs.

Settings such as the device's name are in `~/.config/emend/device.conf`,
written on the first run. On a Raspberry Pi the device is named `emend`. On
other machines it keeps the machine's own host name.

### Updates

Emend looks for a new version once a day and shortly after it starts, and
says so in the UI when there is one. Nothing is installed until you press
**Update** there. Audio may cut out for a few seconds while the engine
switches. If an update fails, the version you had is put back.

You can also look for a new version yourself, under **⋯**. To turn the daily
check off, set `update_check = no` in `device.conf`.

Emend checks that a release is signed by its developer before installing it.
If one changes system settings and your user needs a password for `sudo`, the
UI shows a command to run on the device instead.

**From v0.1.2 or older** there is no update button yet: install the new
version as above, but with `deploy/emend-setup.py --restart-engine`. Your
settings are kept, and the `emend` checkout isn't needed any more.

### On a desktop PC

A desktop's sound server (PipeWire or PulseAudio) normally holds every sound
card. Emend needs its sound card to itself. Use a separate card for Emend
and turn that card off in the desktop. In the sound settings or in
`pavucontrol`, under *Configuration*, set the card's profile to **Off**. The
setup warns when a sound server is running.

The setup also changes a few things for the whole machine, which matters more
on a shared desktop than on a dedicated Pi:

- It adds you to the `audio` and `input` groups. `input` lets the engine read
  knobs and remotes, but it also lets any program you run read every keyboard.
- It lets programs without root use ports 80 and up, so the web server can
  serve the UI on 80 and 443.
- Members of `audio` may run at realtime priority and lock memory, which the
  engine needs to play without dropouts.

## Open the UI

On any computer on the same network, open **https://&lt;name&gt;.local/**,
for example `https://emend.local/`. You can also use the device's IP address.

The device makes its own HTTPS certificate. Browsers only let a page use the
microphone over a trusted connection, so trust the certificate once on each
computer you'll measure from:

1. Download **http://&lt;name&gt;.local/emend-ca.crt**.
2. Trust it:
   - **macOS:** open it, then in Keychain Access set it to *Always Trust*.
   - **Windows:** open it, choose *Install Certificate*, and place it in
     *Trusted Root Certification Authorities*.
   - **Linux:** import it in the browser's certificate settings, under
     *Authorities*.
   - **iOS:** install the profile, then turn it on under Settings → General →
     About → Certificate Trust Settings.

Until you do, the browser shows a warning. You can click through it, but the
microphone won't work.

## First setup

1. On a new device the UI says the setup can't be edited yet. Press
   **Start fresh**: you get one empty **Master** bus, with nothing routed.
2. Open **Device settings** and choose the sound card for the outputs, and
   for the inputs if your music comes in through the card.
3. Add the inputs and outputs the card has, route the inputs through Master
   (and any buses you add, such as crossovers) to the outputs, and check
   that every speaker plays.
4. Press **Enter Studio** to measure: speaker levels, delays, crossover
   alignment and room EQ.

Use **Save backup** to keep a copy of a setup you like.

## Bluetooth

On a Raspberry Pi with a Bluetooth adapter (built in, or a USB dongle) the
setup turns Bluetooth on. The device is always discoverable and pairable as
**emend** (`bluetooth_name` in device.conf), without a code, so phones,
knobs and remotes pair from their own Bluetooth menu, several at once.
Anyone in range can pair, a keyboard as well as a knob. If the Pi's console
logs in by itself, a paired keyboard can type commands into it, so the setup
warns you to turn console autologin off.

Plug a USB dongle in before running the setup; with `bluetooth = auto` an
adapter added later needs the setup run again. Some dongles (cheap CSR
clones especially) only show up when plugged in before the Pi powers on.

## When something's wrong

- **No sound, or the device isn't listed:** check that nothing else holds
  the card (see *On a desktop PC*), then check the engine's log with
  `journalctl --user -u emend-engine -e`.
- **The page doesn't load:** check the web server with
  `systemctl --user status emend-web`, and try the IP address in case mDNS
  (`.local` names) doesn't work on your network.
- **Clicks or dropouts:** a heavy job on the same machine, such as a build,
  can starve the audio. On a Pi, also check the power supply.

## License

Emend's releases are under the
[Creative Commons Attribution-NoDerivatives 4.0](https://creativecommons.org/licenses/by-nd/4.0/)
license. You may use them for any purpose and pass on unmodified copies,
crediting Emend. You may modify them for yourself, but not share modified
versions. The full terms are in `LICENSE.txt`, and those of the software by
others in Emend are in `THIRD-PARTY.txt`, both in every bundle.
