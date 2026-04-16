Below is a list of supported ESP32 chips and some of their key features.
> [!NOTE]
> While any board with a supported chip should work, there's also a list of tested and verified boards below.

# Supported Chips
These are the chips that have been tested and verified with the Fabrica-IO ESP32 Hub platform, as well as a list of key features supported by each chip.

| Chip Family   | DAC Support        | SDMMC Support      | Logger Interface                                                 |
| ------------- | :----------------: | :----------------: | ---------------------------------------------------------------- |
| ESP32         | :white_check_mark: | :white_check_mark: | [Serial](https://github.com/FabricaIO/logreceiver-SerialLogger)  |
| ESP32-S3      | :x:                | :white_check_mark: | [USB CDC](https://github.com/FabricaIO/logreceiver-USBCDCLogger) |
| ESP32-C3      | :x:                | :x:                | [USB CDC](https://github.com/FabricaIO/logreceiver-USBCDCLogger) |


# Tested Boards
These are boards that have been tested and verified to work. Boards that are clones or similar enough to these can be used as drop-in replacements. The Platform-IO board definition that works for each board is given, as well as a link to an example place to purchase, though no guarantee is made that purchase links will always be valid.

If you want to use a board not on this list, you can try finding a compatible [Platform-IO board definition](https://docs.platformio.org/en/latest/boards/#espressif-32) and adding it in the [app project menu](https://github.com/FabricaIO/FabricaIO-App/wiki/App-Usage#project-menu). The most important thing in finding a compatible board definition is to match the chip family (see above), the flash storage size, and if there is PSRAM for the chip on the device in question. If a board definition matches those three elements, it has a decent chance of working. You can also add a [custom board](https://docs.platformio.org/en/latest/platforms/creating_board.html) but that is beyond the scope of this document.

| Name                    | Platform-IO Definition     | Purchase Link                                                                       |
| ----------------------- | -------------------------- | ----------------------------------------------------------------------------------- |
| Firebeetle ESP32-E      | dfrobot_firebeetle2_esp32e | [DF Robot](https://www.dfrobot.com/product-2231.html)                               |
| ESP32-DevKit            | esp32doit-devkit-v1        | [Amazon](https://www.amazon.com/ESP-WROOM-32-Development-Microcontroller-Integrated-Compatible/dp/B08D5ZD528) |
| ESP32-DevKit-C          | esp32doit-devkit-v1        | [Amazon](https://www.amazon.com/ESP-WROOM-32-Development-Microcontroller-Integrated-Compatible/dp/B0CR5Y2JVD) |
| WEMOS LOLIN S3          | lolin_s3                   | [Ali Express](https://www.aliexpress.us/item/3256804457160611.html)                 |
| ESP32-S3 N16R8 generic  | lolin_s3                   | [Ali Express](https://www.aliexpress.us/item/3256807743520878.html) NB: Variant is N16R8|
| Adafruit QT Py ESP32-S3 | adafruit_qtpy_esp32s3_n4r2 | [Adafruit](https://www.adafruit.com/product/5426)                                   |
| Adafruit QT Py ESP32-C3 | adafruit_qtpy_esp32c3      | [Adafruit](https://www.adafruit.com/product/5405)                                   |
| ESP32-S3 Zero           | adafruit_qtpy_esp32s3_n4r2 | [Waveshare](https://www.waveshare.com/product/esp32-s3-zero.htm)/[Ali Express](https://www.aliexpress.us/item/3256806984814685.html)                 |
| ESP32-C3 Zero           | adafruit_qtpy_esp32c3      | [Waveshare](https://www.waveshare.com/product/esp32-c3-zero.htm)/[Ali Express](https://www.aliexpress.us/item/3256806984814685.html)                 |
| ESP32-C3 Supermini      | adafruit_qtpy_esp32c3      | [Amazon](https://www.amazon.com/DWEII-Development-Supermini-Bluetooth-Expansion/dp/B0DMQYS1VV)|
| ESP32-C3 Supermini Plus | adafruit_qtpy_esp32c3      | [Ali Express](https://www.aliexpress.com/item/3256807958665407.html)                |