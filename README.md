# PT35 Pocket Terminal

Raspberry Pi 4B-based pocket terminal. This repository is the home for the PT35's device-specific software, services, button mappings, hardware notes, and integrated NFC tooling.

## NFC (work in progress)
- Internal M5Stack ST25R3916 on I2C bus 1, address 0x50; direct 3.3 V supply (board modified to bypass its original regulator); IRQ not connected.
- ISO15693/NFC-V inventory, UID reads and addressed read-only block dumps work using Python and smbus2.
- Optional Proxmark3/Iceman USB backend is under development.
- Never commit captured RFID/NFC dumps, passwords, hardware secrets, network credentials or private configuration.

## FMI Print Pet

The [Print Pet](print_station/README.md) is a separate Orange Pi receipt kiosk in this repository. The [Creative Freedom guide](print_station/CREATIVE_FREEDOM.md) explains Receipt Designer and Meme Studio. The [Creative Receipts guide](print_station/CREATIVE_RECEIPTS.md) covers the Epson, guest tools, NFC and e-paper authorization, diagnostics and deployment.

## Related projects
- [Collar Pet](https://github.com/DakotaWolfi/collar-pet) — Collar Pet firmware and ST25DV16K mailbox endpoint
- [Vision Pi](https://github.com/DakotaWolfi/vision_pi) — Remote Eye / wireless camera and viewer components

## Migration notes
The current working PT35 was configured manually. Before replacing files or installing services, make a filesystem inventory and preserve a local backup. Test changes in a separate working directory. PT35-specific programs belong here; Collar Pet and Vision code should be copied to their repositories only after comparison with the versions already committed.

To be added from PT35 after inventory: nfcv_scan.py, nfcv_dump.py, pt35_nfc.py, pt35_nfc_gui.py, install_pt35_nfc.sh and the active device services. A new Git checkout must not overwrite the live ~/pt35-nfc archive.
