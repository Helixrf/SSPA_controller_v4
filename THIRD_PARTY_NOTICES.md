# Third-Party Notices

The HelixRF firmware includes the open-source and vendor components below. Each remains the property of its authors and under its own license.

## Display firmware (ESP32-P4)

| Component | Version | License |
|---|---|---|
| [ESP-IDF](https://github.com/espressif/esp-idf) (includes FreeRTOS, lwIP, Mbed TLS and others) | 5.5.4 | Apache-2.0; bundled parts under their own licenses |
| [LVGL](https://github.com/lvgl/lvgl) | 9.5.0 | MIT |
| [esp_lvgl_port](https://components.espressif.com/components/espressif/esp_lvgl_port) | 2.5.0 | Apache-2.0 |
| [esp_hosted](https://components.espressif.com/components/espressif/esp_hosted) | 2.12.9 | Apache-2.0 |
| [esp_wifi_remote](https://components.espressif.com/components/espressif/esp_wifi_remote) | 1.6.4 | Apache-2.0 |
| [wifi_remote_over_eppp](https://components.espressif.com/components/espressif/wifi_remote_over_eppp), [eppp_link](https://components.espressif.com/components/espressif/eppp_link), [esp_serial_slave_link](https://components.espressif.com/components/espressif/esp_serial_slave_link) | 0.3.3, 1.1.6, 1.1.2 | Apache-2.0 |
| [mDNS](https://components.espressif.com/components/espressif/mdns) | 1.13.0 | Apache-2.0 |
| LCD and touch drivers (EK79007, esp_lcd_touch, FT5x06, GT911) | 1.0.4, 1.2.1, 1.1.1, 1.1.3 | Apache-2.0 |
| [esp_littlefs](https://github.com/joltwallet/esp_littlefs) | 1.22.3 | MIT |
| [littlefs](https://github.com/littlefs-project/littlefs) | bundled | BSD-3-Clause |

## Controller firmware (STM32G474)

| Component | License |
|---|---|
| STM32G4 HAL/LL drivers (STMicroelectronics) | BSD-3-Clause |
| CMSIS (Arm) and STM32G4 device files | Apache-2.0 |
| STM32 USB Device Library (STMicroelectronics) | ST SLA0044 |
| newlib-nano (GNU Arm Embedded Toolchain) | BSD-style, various |

Full license texts are available from the projects linked above and in the vendor packages. Standard texts: [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0), [MIT](https://opensource.org/license/mit), [BSD-3-Clause](https://opensource.org/license/bsd-3-clause).
