<img src="icon.png" width="128" alt="NOTORYX Forge icon">

# NOTORYX Forge releases

Downloads for NOTORYX Forge, a desktop app for programming and flashing Meshtastic and MeshCore radios with no internet, no account and no cloud.

- **Every change checked twice:** Forge reads every setting from the radio and saves a snapshot. Changed fields are highlighted with their old values, and nothing is written until you've reviewed a list of exactly what will change. Afterwards Forge reads the radio back and tells you whether it kept the new settings.
- **Nothing gets lost:** hidden values such as the Wi-Fi password and the radio's private key go back untouched, and settings newer than Forge knows about survive the round trip.
- **Meshtastic and MeshCore:** every Meshtastic setting and channel; MeshCore companion, repeater and room-server settings, channels and keys. Over USB, Wi-Fi or Bluetooth.
- **Firmware updates in a click:** when Meshtastic or MeshCore publish new firmware, a new Forge firmware pack is built here and Forge offers it. Each radio then updates with one click and keeps its settings, or use Update all for every plugged-in radio.
- **Firmware ready offline:** installers carry the official Meshtastic Beta and MeshCore release firmware for every supported board, with a checksum for every file.
- **Restore and copy:** put a radio back to any earlier snapshot, or copy one radio's settings to another, which keeps its own name and keys.
- **Team kits:** set up Tech1, Tech2 and so on with shared channels, new keys and the same radio settings in one go. Save a kit locked with a passphrase to send it safely.
- **Settings Doctor:** checks every radio as you edit and explains problems in plain words, with a one-click fix where there's a safe one.
- **Fleet:** every radio you've read, plugged in or not, with notes on who has it and where, side by side comparison, a spreadsheet export and printable radio cards.
- **Share safely:** channel links and QR codes for phones, and templates that leave out names, keys and passwords.
- **Program over the mesh:** read and change a Meshtastic radio, or a MeshCore repeater or room server, on a hill or a roof through the radio on your cable, encrypted to that radio alone.

## Latest

**[0.1.0 test.11](https://gitlab.com/notoryx1/notoryx-forge-releases/-/releases/v0.1.0-test.11)** (2026-12-14, test build): program MeshCore repeaters and room servers over the mesh with their admin password. If you have test.7, update: test.7 looks for new firmware at an address that no longer exists.

All releases: [Releases](https://gitlab.com/notoryx1/notoryx-forge-releases/-/releases).

## Which file

| File | For |
|---|---|
| `NOTORYX-Forge_<version>_universal.dmg` | Mac (Intel and Apple Silicon). Unsigned: right-click the app and choose Open the first time |
| `..._slim.dmg`, `..._slim.exe`, `..._slim.deb`, `..._slim.AppImage` | The same apps without firmware inside (4 to 13 MB; the AppImage is about 85 MB because it carries its own system libraries). Forge downloads the firmware pack when you first update a radio |
| `NOTORYX-Forge_<version>_universal.app.zip` | The same Mac app without the disk image |
| `NOTORYX-Forge_<version>_x64-setup.exe` | Windows 10 and 11. SmartScreen may warn because it isn't signed: choose More info, then Run anyway |
| `NOTORYX-Forge_<version>_amd64.deb` / `.AppImage` | Linux on a PC |
| `NOTORYX-Forge_<version>_arm64.deb` | Raspberry Pi 4 or 5 with 64-bit Raspberry Pi OS (Bookworm) |
| `NOTORYX-Forge-firmware-pack.zip` | The firmware pack alone, to import into Forge from a USB stick (Firmware → Import pack) |
| `SHA256SUMS` | Checksums for every file |

Full installers are large (about 600 MB) because the firmware for every board is inside, so they work with no internet at all. With internet, take a slim one.

On Linux and the Pi, add yourself to the `dialout` group once so Forge can open USB radios: `sudo usermod -aG dialout $USER`, then log out and back in.

## Firmware

Firmware packs are published here as their own releases ("Firmware pack: …"), built automatically each time Meshtastic (Beta) or MeshCore publish new firmware. Forge reads `latest.json` from this project to offer them.

Firmware files are unchanged copies of the official releases. Meshtastic firmware is GPL-3.0 and MeshCore firmware is MIT; each pack's `LICENSES/SOURCE.md` links the exact source code for those versions. NOTORYX Forge isn't made by or affiliated with Meshtastic or MeshCore. Meshtastic® is a registered trademark of Meshtastic LLC.

## Status

Early test builds. What has been checked on real hardware:

- **Meshtastic over USB, Wi-Fi and Bluetooth:** reading every setting, writing a change, the radio restarting, and the read-back matching. Team kits and full restores.
- **MeshCore companion over USB and Bluetooth:** reading every setting and channel, writing and reading back, team kits, restoring the original settings.
- **Firmware:** Full install and Update on a Heltec V3 (ESP32-S3); a Meshtastic T1000-E switched to update mode by itself, took the update and came back with its settings in 14 seconds.
- **Installers:** installed and opened on clean Windows, macOS, Ubuntu, Debian and Debian arm64 test machines.

Not yet checked: programming over the mesh (Meshtastic or MeshCore), MeshCore boards switching to update mode by themselves, Bluetooth on Windows and Linux, MeshCore repeater and room-server firmware on a radio, and the installers on real desktop PCs and a real Raspberry Pi.

## Problems or ideas

Open an issue on this project.

---
🛠️ AI-assisted: built with Anthropic's Claude, directed and reviewed by [BaconDisk22](https://github.com/BaconDisk22). Checked by automated tests and CI; review before relying on it.
