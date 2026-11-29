# Status

Watch: SM-R870, bootloader `R870XXS2JZG3`, One UI 6 Watch `R870XXU1IYI1`.

| Item | State |
|---|---|
| Boot, display, boot splash | works |
| `/data` encryption | works, with the JZG3 trustlets |
| Both cores, Wi-Fi, Magisk | work |
| Charge limit (`batt_full_capacity`) | works on the wireless pad |
| CPU idle (C2), system sleep | work |
| Sensors, Samsung Health, GPS | work |
| Bluetooth, phone pairing | work |

SM-R860: ran a build from before the CIP merge. The current build has not been booted.

## Partition sizes

The same on the SM-R870 and the SM-R860.

| Partition | Bytes |
|---|---|
| `boot` | 37 748 736 |
| `dtbo` | 8 388 608 |
| `vbmeta`, `vbmeta_system` | 524 288 |
| `metadata` | 33 554 432 |
| `super` | 5 368 709 120 |
| `userdata` | 8 942 256 128 (the factory f2fs uses 2 GiB of it) |
