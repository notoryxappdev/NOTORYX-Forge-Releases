<p align="center"><img src="images/header.png" alt="NOTORYX Forge" width="900"></p>

# NOTORYX Forge releases

Downloads for NOTORYX Forge, a desktop app for programming and flashing Meshtastic and MeshCore radios with no internet, no account and no cloud.

<p align="center"><img src="images/screenshots/02-program.png" alt="Editing a Meshtastic radio: changed fields show their old values" width="900"></p>

- **Every change checked twice:** Forge reads every setting from the radio and saves a snapshot. Changed fields are highlighted with their old values, and nothing is written until you've reviewed a list of exactly what will change. Afterwards Forge reads the radio back and tells you whether it kept the new settings.
- **Nothing gets lost:** hidden values such as the Wi-Fi password and the radio's private key go back untouched, and settings newer than Forge knows about survive the round trip.
- **Meshtastic and MeshCore:** every Meshtastic setting and channel; MeshCore companion, repeater and room-server settings, channels and keys.
- **Commands for custom firmware:** type any command to a MeshCore radio and see its answer, including commands only a custom firmware has. Forge asks before ones it knows are risky.
- **Team kits:** set up Tech1, Tech2 and so on with shared channels, new keys and the same radio settings in one go, each radio written and checked in turn. Each radio keeps its own device keys.
- **Firmware ready offline:** one firmware pack holds the official Meshtastic Beta and MeshCore release firmware for every supported board, with a checksum for every file. Forge downloads it on first start, or you import it from a USB stick.
- **ESP32 flashing built in:** Update (keeps settings) or Full install over USB, with checksum, chip and flash-size checks before anything is written.
- **Firmware updates in a click:** when Meshtastic or MeshCore publish new firmware, a new Forge pack is built and Forge offers it. Each radio then updates with one click and keeps its settings, or use Update all for every plugged-in radio.
- **Restore and copy:** put a radio back to any earlier snapshot, or copy one radio's settings to another, which keeps its own name and keys.
- **Looks for any light:** BLACKOUT (default), Forge, Daylight, Red night and Night-vision safe, with a dimmer for the night looks.

## Screenshots

From the built-in demo radio with example data.

| | |
|---|---|
| <img src="images/screenshots/01-radios.png" alt="Radios: USB, Wi-Fi and Bluetooth"><br>Find radios on USB, Wi-Fi or Bluetooth | <img src="images/screenshots/03-review.png" alt="Review before writing"><br>Review exactly what will change |
| <img src="images/screenshots/04-verified.png" alt="Read back after the write"><br>Read back after every write | <img src="images/screenshots/05-team-kit.png" alt="Team kit"><br>Team kit for several radios |
| <img src="images/screenshots/06-esp32-flash.png" alt="ESP32 flashing"><br>ESP32 flashing with chip and flash checks | <img src="images/screenshots/07-meshcore.png" alt="MeshCore repeater settings"><br>MeshCore repeater settings |
| <img src="images/screenshots/08-snapshots.png" alt="Snapshots"><br>Snapshots kept on this computer | |

## Latest

**[0.1.0 test.15](https://github.com/notoryxappdev/NOTORYX-Forge-Releases/releases/tag/v0.1.0-test.15)** (test build): a Commands page that sends any command to a MeshCore radio, including ones only a custom firmware has, with a warning before ones Forge knows are risky. Error messages can no longer show a new admin password. The Commands page has been tried on one real radio over USB, with commands that only read information.

Earlier: [0.1.0 test.14](https://github.com/notoryxappdev/NOTORYX-Forge-Releases/releases/tag/v0.1.0-test.14) (NOTORYX FHSS as a third firmware choice, custom firmware left alone, MeshCore radios recognized sooner), [0.1.0 test.13](https://github.com/notoryxappdev/NOTORYX-Forge-Releases/releases/tag/v0.1.0-test.13) (frequency hopping settings for MeshCore radios whose firmware supports it), [0.1.0 test.12](https://github.com/notoryxappdev/NOTORYX-Forge-Releases/releases/tag/v0.1.0-test.12) (offline web flasher for ESP32 boards, region reminder, help when a radio isn't found, downloads and firmware updates from GitHub), [0.1.0 test.11](https://github.com/notoryxappdev/NOTORYX-Forge-Releases/releases/tag/v0.1.0-test.11) (MeshCore repeaters and room servers programmed over the mesh), 0.1.0 test.10 (MeshCore 1.19.0 firmware, more boards), 0.1.0 test.7 (one-click firmware updates, restore from snapshots), 0.1.0 test.6 (MeshCore Bluetooth), 0.1.0 test.5 (Meshtastic Bluetooth), 0.1.0 test.4 (BLACKOUT look and icon), 0.1.0 test.3 (MeshCore programming, experimental Bluetooth).

## Which file

| File | For |
|---|---|
| `NOTORYX-Forge_<version>_universal_slim.dmg` | Mac (Intel and Apple Silicon). Unsigned: right-click the app and choose Open the first time |
| `NOTORYX-Forge_<version>_x64-setup_slim.exe` | Windows 10 and 11. SmartScreen may warn because it isn't signed: choose More info, then Run anyway |
| `NOTORYX-Forge_<version>_amd64_slim.deb` / `_amd64_slim.AppImage` | Linux on a PC |
| `NOTORYX-Forge_<version>_arm64_slim.deb` | Raspberry Pi 4 or 5 with 64-bit Raspberry Pi OS (Bookworm) |
| `NOTORYX-Forge_<version>_offline-flasher.html` | Offline web flasher for ESP32 boards: open it in Chrome or Edge. Not yet tested on a real board |
| `NOTORYX-Forge-firmware-pack.zip` | The firmware pack, to import into Forge from a USB stick (Firmware → Import pack) on a computer with no internet |
| `SHA256SUMS` | Checksums for every file |

The `_slim` installers are small (about 4 to 85 MB): Forge downloads the firmware on first start. With no internet, download the firmware pack too and import it, or pick the full installer: the same name without `_slim`, with the firmware already inside (about 90 MB for Windows, 600 to 680 MB for the others).

On Linux and the Pi, add yourself to the `dialout` group once so Forge can open USB radios: `sudo usermod -aG dialout $USER`, then log out and back in.

## Firmware

Forge test.12 and newer look for new firmware here; test.11 and older look in the old place and won't find new packs, so update Forge.

Firmware packs are published here as separate releases named "Firmware pack: …", built automatically each time Meshtastic (Beta) or MeshCore publish new firmware. `firmware/latest.json` describes the newest one; Forge reads it to offer updates.


Firmware files are unchanged copies of the official releases. Meshtastic firmware is GPL-3.0 and MeshCore firmware is MIT; each pack's `LICENSES/SOURCE.md` links the exact source code for those versions. NOTORYX Forge isn't made by or affiliated with Meshtastic or MeshCore. Meshtastic® is a registered trademark of Meshtastic LLC.

## Status

Early test builds. What has been checked on real hardware:

- **Meshtastic (firmware 2.7.26):** reading every setting, writing a change in one transaction, the radio restarting, and the read-back matching with nothing else changed. A team kit write (7 of 7 changes read back) and a full restore afterwards.
- **Heltec V3 (ESP32-S3):** Full install and Update of Meshtastic 2.7.26 from the app, and firmware for a bigger board refused with nothing written.
- **Heltec V3 with MeshCore companion 1.18.0:** reading every setting and channel, writing and reading back (also after the restart), a MeshCore team kit, and restoring the original settings exactly.
- **Commands page on a RAK 4631 (MeshCore companion, custom firmware):** commands that only read information, over USB.
- **Meshtastic over Wi-Fi (TCP):** reading, writing a change and restoring it, read back after each restart.
- **Meshtastic over Bluetooth on a Mac:** pairing from scratch with the PIN, reading, writing a change and restoring it, read back after each restart.
- **MeshCore over Bluetooth on a Mac (Heltec V3, companion 1.18.0):** pairing from scratch with the PIN, reading every setting and channel, writing a change and changing it back, each read back.
- **Installers:** each one installed and opened on clean GitHub-hosted machines: Windows Server 2022 and 2025, macOS 15, Ubuntu 22.04 and 24.04, Debian 12, the AppImage, and Debian 12 and 13 on arm64 (the bases of Raspberry Pi OS).

Not yet checked: commands that change something, Bluetooth on Windows and Linux, MeshCore repeater and room-server firmware on a radio, UF2 flashing from the app, other ESP32 chips, and the installers on real desktop PCs and a real Raspberry Pi.

## Problems or ideas

Open an issue on this repo.

---
🛠️ AI-assisted: built with Anthropic's Claude, directed and reviewed by a human maintainer. Checked by automated tests and CI; review before relying on it.

<!-- disclaimer:start -->
## Disclaimer

### Radio use and FCC rules

NOTORYX Forge is software that controls a radio. It doesn't certify a transmitter, grant a license or decide whether a setting is legal. You are responsible for what your radio transmits. Before you transmit, check your exact radio, antenna, firmware, settings and region against the manufacturer's instructions and the rules that apply to you. Forge can change a radio's frequency, power and firmware. A suggested setting, a region or a team kit in Forge is not proof of compliance, and a device's equipment authorization may not cover it with different firmware.

- **United States, license-free use (FCC Part 15):** check the equipment authorization for your device and follow its conditions on antenna, power, installation and RF exposure. Being inside 902–928 MHz doesn't make every radio, antenna, power level, bandwidth or operating mode legal. Part 15 devices must not cause harmful interference and must accept any they receive. If the FCC tells you to stop because of harmful interference, stop until it is fixed.
- **Amateur radio (FCC Part 97):** if you operate under amateur rules instead, you need the right license and must follow the rules on bands, station identification and permitted traffic. Messages encoded to obscure their meaning are restricted, so don't assume that mesh encryption is allowed on amateur bands.
- **Outside the United States:** follow your own regulator. Frequencies, power, antenna limits, permitted modes and duty-cycle limits differ, so don't copy settings from another country without checking.
- **Frequency hopping:** turning hopping on, or passing a rule check in the software, doesn't make a radio compliant. The checks are estimates, not a certification.

Official references: [FCC equipment authorization search](https://apps.fcc.gov/oetcf/eas/reports/GenericSearch.cfm), [47 CFR § 15.5 (Part 15 conditions)](https://www.ecfr.gov/current/title-47/section-15.5), [§ 15.203 (antennas)](https://www.ecfr.gov/current/title-47/section-15.203), [§ 15.247 (spread-spectrum and digitally modulated devices)](https://www.ecfr.gov/current/title-47/section-15.247) and [§ 97.113 (prohibited amateur transmissions)](https://www.ecfr.gov/current/title-47/section-97.113). This is general information, not legal advice or a ruling on your equipment.

### Privacy and limits

- **Flashing can go wrong.** Writing firmware or settings can erase a radio, replace its keys or leave it unable to start. Back up first, use the right file for your exact board, and attach the antenna before you power it on.
- **Protect keys and kits.** Snapshots, backups and team kits can hold private keys, channel keys and Wi-Fi passwords. Keep them private and never attach one to an issue. Backing up or restoring over Wi-Fi sends the private key unencrypted, so use USB when you can.
- **Testing is limited.** These are early test builds. Backing up, installing and restoring in one go, and restoring a radio's identity, have only been tested against simulated radios.
- **Not for emergencies or life safety.** Delivery and range are never guaranteed. Carry another way to call for help, such as a phone, a satellite messenger or a locator beacon.
<!-- disclaimer:end -->
