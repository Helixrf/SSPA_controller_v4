# HelixRF SSPA Controller V4: Firmware

Release firmware for the HelixRF SSPA Controller V4, a controller for solid-state RF power amplifiers.

- **Controller** firmware runs on the STM32G474VE main board.
- **Display** firmware runs on the ESP32-P4 touch display.

Download from [**Releases**](https://github.com/Helixrf/SSPA_controller_v4/releases/latest). This repository distributes binaries only; source code is not included.

## Web flashing at helixrf.com

Flash both boards from your browser. Files stay on your computer.

| Board | Web flasher | File | Address |
|---|---|---|---|
| Display (ESP32-P4) | [helixrf.com/tools/esp-flasher](https://helixrf.com/tools/esp-flasher/) | `display4-v106_full.bin` or `display4-v106-chipv3_full.bin` | `0x0` |
| Controller (STM32G474) | [helixrf.com/tools/stm32-flasher](https://helixrf.com/tools/stm32-flasher/) | `controller4-v106_full.bin` | `0x08000000` |

Step-by-step instructions are under [Flashing](#flashing).

## Which file do I need?

### Display (ESP32-P4)

| ESP32-P4 silicon | Update (app only) | Full image (USB, at `0x0`) |
|---|---|---|
| v1.x | `display4-v106.bin` | `display4-v106_full.bin` |
| v3.x | `display4-v106-chipv3.bin` | `display4-v106-chipv3_full.bin` |

> **Match the chip revision.** A v1.x image does not run on v3.x silicon, or the reverse. The wrong image boot-loops with no bootloader output and the board looks dead. Flashing the correct full image recovers it.

To check your revision, connect the display by USB-C to the [ESP Flasher](https://helixrf.com/tools/esp-flasher/); it shows the silicon revision after connecting.

### Controller (STM32G474VE)

| File | Use | Address |
|---|---|---|
| `controller4-v106.bin` | Update from the display's browser app | `0x08004000` |
| `controller4-v106_full.bin` | Bootloader + application, first-time flash or recovery | `0x08000000` |

## Flashing

**Remove RF drive and switch off the PA supply before flashing.**

### First-time install (web flasher)

Flash the `_full.bin` files over USB-C using the web flashers at [helixrf.com/tools](https://helixrf.com/tools). Use a data cable and Chrome or Edge on a computer. Both boards have **BOOT** and **RESET** buttons side by side.

**Download (DFU) mode:** hold **BOOT**, press and release **RESET**, then release **BOOT**.

#### 1. Display

1. Connect the display's USB-C port to the computer.
2. Open the [ESP Flasher](https://helixrf.com/tools/esp-flasher/), click **Connect** and select the port. If it does not connect, enter download mode and try again.
3. Choose `display4-v106_full.bin` (chip v1.x) or `display4-v106-chipv3_full.bin` (chip v3.x).
4. Leave the flash address at `0x0`, tick the confirmation box and click **Flash firmware**. The board restarts when done; press **RESET** if it does not.

#### 2. Controller

1. Connect the controller's USB-C port and enter DFU mode.
2. **Windows only, once:** run [Zadig](https://zadig.akeo.ie), choose **Options > List All Devices**, select the STM32 bootloader (USB ID `0483:DF11`) and install the **WinUSB** driver. Change that device only.
3. Open the [STM32 Flasher](https://helixrf.com/tools/stm32-flasher/), click **Connect** and select the STM32 bootloader.
4. Choose `controller4-v106_full.bin`, leave the address at `0x08000000`, tick the confirmation box and click **Flash firmware**.
5. If the controller does not restart, press **RESET**.

**Desktop alternative:** [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html). Select **USB**, open the `_full.bin`, set `0x08000000` and download. It uses ST's own driver, so skip the Zadig step.

## Updating

Use the files without `_full` in their names.

- **Display:** upload the `.bin` for your chip revision from the browser update page.
- **Controller:** upload `controller4-v106.bin` from the display's browser app. The display sends it to the controller over the internal serial link.

## Command-line flashing (optional)

```
esptool.py --chip esp32p4 -p COMx -b 921600 write_flash 0x0 display4-v106_full.bin
dfu-util -a 0 -s 0x08000000:leave -D controller4-v106_full.bin
STM32_Programmer_CLI -c port=SWD -w controller4-v106_full.bin 0x08000000 -v -rst
```

For v3.x silicon use `display4-v106-chipv3_full.bin`. The last line is for ST-Link.

## Safety

RF power amplifiers involve lethal voltages, high current and high RF power. After any firmware change, check protection trips, band and LPF selection, and PTT sequencing at low power into a dummy load before normal operation. Operate only within the terms of your radio licence.

## Support

- Website: <https://www.helixrf.com>
- Community: <https://www.facebook.com/groups/helixrf>

## License

Proprietary firmware, free to use on HelixRF hardware. See [LICENSE.md](LICENSE.md). Open-source components are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
