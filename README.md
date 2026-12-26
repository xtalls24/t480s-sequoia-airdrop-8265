# ThinkPad T480s — macOS Sequoia 15.8 / Intel 8265 AirDrop

OpenCore EFI checkpoint for a ThinkPad T480s running Sequoia, with Wi-Fi, Bluetooth, and two-way AirDrop on the Intel 8265. Device identifiers have been removed, so this EFI needs your own SMBIOS values before use.

## Hardware

| Component | Details |
| --- | --- |
| Laptop | Lenovo ThinkPad T480s |
| CPU | Intel Core i5-8350U |
| Graphics | Intel UHD Graphics 620 |
| Memory | 16 GB RAM |
| Wi-Fi | Intel Wireless-AC 8265, PCI ID `8086:24fd` |
| Bluetooth | Bluetooth 4.2 |
| Audio | Realtek ALC257 |
| macOS | Sequoia 15.8, build `24H23` |
| SMBIOS | `MacBookPro15,2` |

## Feature status

| Feature | Status |
| --- | --- |
| Wi-Fi | Working |
| Bluetooth | Working |
| AirDrop | Sending and receiving tested by the device owner |
| Sleep / wake | Working |
| Brightness control | Working |
| Audio | Working |
| Battery reporting | Working |

## Wireless configuration

Wi-Fi and AWDL use [`isaacmateosv/ForbiddenItlwm`](https://github.com/isaacmateosv/ForbiddenItlwm), branch `iwm-8265-awdl` at commit `d0dfc9e`, alongside `BTLEAdvFixup.kext`. The configuration also enables `IntelBluetoothFirmware.kext`, `BlueToolFixup.kext`, and `IntelBluetoothInjector.kext`.

Complete `boot-args` from `EFI/OC/Config.plist`:

```text
-v -btleadv -btleadvlegacy -itlawdliface -itlawdlnativeup -itlawdlcoexdata -itlawdlmitx -itlawdlelicit -itlawdlcaps itlawdltxqueue=4096 -itlawdlsvcmerge -itlawdlawsync -iwmawdlmac -iwmawdltx -iwmawdlmulti
```

## Using this EFI

1. Copy `EFI/` to your own EFI partition; keep a backup of your current setup first.
2. Generate unique SMBIOS values for `MacBookPro15,2`. Replace `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM` in `EFI/OC/Config.plist` with your own valid values before booting. The published values are placeholders: `REDACTED-SERIAL`, `REDACTED-MLB`, `REDACTED-SYSTEM-UUID`, and the bytes `REDACT`.
3. Check the sanitized boot-entry path in the plist and adjust it for your installation if needed. Review the rest of the configuration against your hardware before using it.

Do not copy someone else's SMBIOS identifiers into your setup.

## Credits and licenses

Thanks to **isaacmateosv** for the `ForbiddenItlwm` fork and **retropineaple** for `BTLEAdvFixup`. These upstream projects are distributed under the **GNU General Public License (GPL)**; follow each project's license terms, including any required notices, license text, and source availability when redistributing their work. Other components in this EFI retain their respective upstream licenses.
