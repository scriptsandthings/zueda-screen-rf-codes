# ZUEDA 100-inch projector screen: RF commands

Broadlink RF captures for a ZUEDA 100-inch motorized projection screen, part number **ZUE-PS-E100169-A** (ASIN B084FY7TBF). Includes Up, Stop and Down.

## Tested setup

- Broadlink RM4 Pro with Broadlink Manager v2, reporting **315 MHz**.
- Commands were learned from the screen remote and tested on one screen.
- These are captures from one remote. The receiver may use a paired or unit-specific code; compatibility with other screens has not been verified.
- The exact frequency and modulation were not independently measured. The 315 MHz value is the Broadlink Manager's reported band.

## Import into Broadlink Manager

Import [`broadlink-manager.json`](broadlink-manager.json) through the command import feature. Select your own Broadlink blaster and area after import; the file intentionally contains no local entity ID, MAC address, IP address, or room name. Test Up, Stop and Down individually while watching the screen.

The file contains Broadlink binary packets encoded as base64, not Flipper `.sub` files. Automatic stopping at a saved position is not part of these RF signals; it requires a separate timed automation.

## Provenance

Captured from an owner-operated remote, with successful replay through Broadlink. No claim is made that the codes work across all devices with this model number.
