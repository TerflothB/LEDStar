# LEDStar

LEDStar registers Eisstern01, Weihnachtsstern01 and Spheric Rainbow01 and
provides their two palettes. Feuerstern is a preset using WLED's Candle effect.
The palette registration requires a WLED version with `UsermodPalette` support.
The usermod version and intended WLED compatibility are defined in
`library.json` and embedded during the firmware build. The Usermods settings
page displays them alongside the read-only registration status.
Run `python -B -m unittest usermods.LEDStar_v2.test_build_metadata` to check the
build metadata integration.

Add `custom_usermods = LEDStar` to a custom PlatformIO environment and build
and flash that firmware first. Effect and usermod palette IDs depend on the
running firmware and other enabled usermods. Rerun the installation after
changes to effect or palette registration order. Selecting an effect directly
does not select its LEDStar palette: use its preset.

## Build profiles

Set `custom_ledstar_profile` in each PlatformIO environment:

```ini
custom_ledstar_profile = node
```

The supported values are `node` (the default), `ddp_controller`, `sparky_v1`
and `sparky_v2`. Unknown values fail the build. The selected profile is shown
under **Settings > Usermods** and reported as `ledstar_profile` in `/json/info`;
both installers use it automatically. The firmware does not detect the actual
hardware: select the correct build for the device.

## Hardware configuration

On a fresh filesystem or after a factory reset, LEDStar applies the hardware
profile automatically. Existing configurations are preserved, including when
flashing a different profile; use **Apply Hardware Config** under
**Settings > Usermods** to replace their LED bus and 2D settings deliberately.
This also clears per-range color-order overrides. The button asks for confirmation.
WLED may also adjust the currently active segments while reinitializing the buses;
presets are not modified. **Hardware Config** reports `Applied` only after the
active buses and saved settings match the profile; errors are shown
instead. The DDP profile neither applies nor changes hardware settings.

The node profile uses 12 WS281x RGB LEDs on GPIO 13 with a global 849 mA limit.
Both Sparky profiles use one SK6812 RGBW LED on GPIO 18 and 12 on GPIO 33,
with a global 840 mA limit; their bus white modes are manual and dual,
respectively. Both use a 1D strip layout, GRB order, RMT, 42 FPS, 55 mA per
LED and disabled per-bus current limits. These values must match the actual
hardware and power supply. Before the usermod runs, WLED initializes its own
build-default buses; configure matching `DATA_PINS` and `PIXEL_COUNTS` in the
PlatformIO environment if those temporary defaults must also match.

For an existing configuration, LEDStar first creates a verified copy named
`/ledstar-h000001.json`, `/ledstar-h000002.json`, and so on. If a hardware
application or save fails, WLED may have partially changed the buses: restore
the backup through `/edit` and reboot. These backups remain on the device and
do not replace an independent backup. The normal WLED configuration save also
serializes the other currently loaded settings. Do not edit or upload
configuration files concurrently with hardware application. If a default
`ledmap.json` defines matrix dimensions, application stops without changing it.
GPIO conflicts also stop application before modifying the configuration.

The node profile retains the original two overlapping 0–11 segments. Both
Sparky profiles use a network segment over LEDs 1–12, a NeoPixel at LED 0,
and the star segment over LEDs 1–12. The DDP profile follows the supplied
five-segment configuration, including its 49-LED total and overlapping
`DDP_ALL` segment. It intentionally retains the supplied boot segment preset:
WLED is switched off and all five segments are deselected. WLED pauses the
playlist while off, and the DDP effect presets apply to selected segments;
the supplied configuration therefore does not automatically proceed to a
visible effect without further user action.

The boot playlists include all four existing LEDStar effects. The installer
does not add the separate Meteor or audio-reactive presets. A profile change
does not migrate or overwrite existing LEDStar-owned presets: installation
stops with a profile mismatch. Presets created by older installers without a
profile marker are treated as `node`. Back up and review those presets and
their boot/playlist references before manually changing profiles.

## Install on the device

Open **Settings > Usermods**, unlock settings if necessary, and select
**Install LEDStar Presets**. The installation status is displayed on that
page and retained across reboots. An interrupted or failed installation
reports an error; it does not automatically retry on boot.

Each attempt that reaches the backup step stores a new copy of `presets.json`
as `/ledstar-b000001.json`, `/ledstar-b000002.json`, and so on. To restore a
backup, download it through WLED's `/edit` file manager, rename it to
`presets.json`, and upload it through `/edit`. These backups consume device
filesystem space and do not protect against loss of or damage to the device.
Keep an independent backup as well. If the backup cannot be created, the
installer stops without changing the preset file.

The installer adds or updates only LEDStar-owned entries, retaining unrelated
presets. WLED can remove ownership markers when a preset is saved through the
UI; in that case installation stops instead of overwriting an unmarked entry.
Stop other preset editors, file uploads, and changes to usermod configuration
during installation. Like the PC installer, the device installer checks for
changes before replacing the file but cannot make that check atomic with
independent file uploads. If replacement fails, use the backup to restore.

## Optional PC installer

The original PC installer remains in `pc_version`. With Node.js 20 or later:

```text
node usermods\LEDStar_v2\pc_version\install.mjs http://WLED-IP backup-presets.json
```

The original `usermods\LEDStar_v2\install.mjs` path remains as a compatibility
entry point. The backup path must not already exist. Unlock WLED settings first if a settings
PIN is configured. The device firmware must report the profile described above;
older firmware without it must first be updated. The installer backs up `presets.json`, adds or updates only
its own entries, and verifies the uploaded file. On subsequent runs it updates
the four effect IDs and the two LEDStar palette IDs in its presets, preserving
other edited settings and playlists. It does not import or delete existing
presets. Stop other preset editors and avoid changing usermod configuration
during installation: checking for concurrent changes cannot make a file upload
atomic. If the upload or
verification fails, restore the backup through WLED's file manager.
WLED may remove the installer ownership marker when a preset is saved through
the UI. If an entry with an installer name no longer has its marker, the
installer stops instead of overwriting it or creating a duplicate.

The PC and device installers use the same preset names and ownership markers.
`npm test` checks their preset defaults for parity when a native C++11 compiler
(`g++`, or the compiler specified by `CXX`) is available; otherwise those
checks are skipped.

On-device JSON serialization may round existing numbers. Before changing the
preset file, the installer checks that integer parts and the first two decimal
places remain unchanged; later decimal places may be rounded. It also checks
JSON structure and string encodings conservatively. If preservation cannot be
established (including for some equivalent string encodings), installation
stops and leaves the preset file unchanged; use the optional PC installer.

Applying the boot playlist changes segment configuration.
It repeats the segment setup at the start of every playlist cycle. The effects
run for ten minutes each, including Feuerstern. The existing boot preset is not
changed; select the new **LEDStar Boot** playlist as the boot preset in WLED
if desired.
