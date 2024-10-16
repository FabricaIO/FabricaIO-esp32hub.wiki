# Setup
Setting up a Fabrica hub is the first step to getting your system working. The preferred method is to use our builder tool on our website which will generate a firmware file that you can flash directly to your device (this is a forthcoming work in progress) and then skip to [Upload Web Interface](#upload-web-interface). For manual setup, please see below.

## Manual Setup
### Toolchain
1. Download and install [Visual Studio Code](https://code.visualstudio.com/).
2. Next, follow the instructions to [install PlatformIO](https://docs.platformio.org/en/latest/integration/ide/vscode.html#ide-vscode).
3. Clone or download this repository to a folder.
4. Open the project folder with in Visual Studio Code.

### Customize Configuration
#### platformio.ini
First rename or copy the `platformio-example.ini` to `platformio.ini`, then close and reopen the project in Visual Studio Code to load the program in PlatformIO. This may take a while to load for the first time. Now you need to customize your project. This involves selecting your target board and adding any additional needed libraries for the devices (actors, sensors, or event receivers) you want to connect to your hub. You can either use the [board explorer](https://docs.platformio.org/en/latest/home/index.html#board-explorer) and [library manager](https://docs.platformio.org/en/latest/home/index.html#library-manager) or edit your `platformio.ini` manually in the three places indicated below. This example has been updated for the `dfrobot_firebeetle2_esp32e` board and the [GenericOutput](https://github.com/FabricaIO/actor-GenericOutput) actor, the [GenericAnalogInput](https://github.com/FabricaIO/sensor-GenericAnalogInput), the [LEDIndicator](https://github.com/FabricaIO/eventreceiver-LEDIndicator) event receiver, and the [SerialLogger](https://github.com/FabricaIO/logreceiver-SerialLogger) log receiver:

> [!WARNING]
> While no devices are required to be included in a configuration, it is strongly recommended to include at least one `LogReceiver` device as this greatly helps with any troubleshooting.

```ini
[env:dfrobot_firebeetle2_esp32e] ; Change your env: here to match your board
platform = espressif32
board = dfrobot_firebeetle2_esp32e ; Change your board here
framework = arduino
monitor_speed = 115200
board_build.partitions = min_spiffs.csv
lib_deps =     
    bblanchon/ArduinoJson@^7.2.0
    alanswx/ESPAsyncWiFiManager@^0.31
    ottowinter/ESPAsyncWebServer-esphome@^3.2.2
    fbiego/ESP32Time@^2.0.6
    ; Add additional libraries here, can be links to git repositories
    adafruit/Adafruit NeoPixel@^1.12.3
    https://github.com/FabricaIO/actor-GenericOutput
    https://github.com/FabricaIO/sensor-GenericAnalogInput
    https://github.com/FabricaIO/eventreceiver-LEDIndicator
    https://github.com/FabricaIO/logreceiver-SerialLogger
```
Save your file after editing and let PlatformIO update.

### DeviceLoader
Next, open the `lib` folder. Inside, rename or copy the `DeviceLoader-example` folder to `DeviceLoader`. Inside the newly renamed `DeviceLoader` folder is a folder called `src`, and inside are two files you'll need to edit:

#### DeviceLoader.h
In this file, you'll need to add the necessary `#include` directive to include to libraries and devices you're adding, as well as declarations for your devices. An example for the [GenericOutput](https://github.com/FabricaIO/actor-GenericOutput) actor, the [GenericAnalogInput](https://github.com/FabricaIO/sensor-GenericAnalogInput) sensor, the [LEDIndicator](https://github.com/FabricaIO/eventreceiver-LEDIndicator) event receiver, and the [SerialLogger](https://github.com/FabricaIO/logreceiver-SerialLogger) log receiver is provided below. Please refer to each device's documentation for details on their configuration options.

```cpp
#pragma once
#include <Arduino.h>
#include <EventBroadcaster.h>
#include <SensorManager.h>
#include <LogBroadcaster.h>
#include <ActorManager.h>
#include <ESP32Time.h>

/******** Put device includes here ********/

#include <LEDIndicator.h>
#include <SerialLogger.h>
#include <GenericOutput.h>
#include <GenericAnalogInput.h>

/******** End device includes ********/

/// @brief Allows for loading of sensor, actor, and receiver devices
class DeviceLoader {
    public:
        DeviceLoader(ESP32Time* RTC);
        bool LoadReceivers();
        bool LoadDevices();
        
        /******** Declare sensor, actor, receiver objects here ********/

        LEDIndicator led{D8, 1};
        SerialLogger slogger;
        GenericOutput output{D3};
        GenericAnalogInput analogInput{A0};

        /******** End sensor, actor, receiver object declarations ********/

    private:
        /// @brief Pointer to an ESP32Time object to use
        ESP32Time* rtc;
};
```
#### DeviceLoader.cpp
Here you'll add the devices to the respective `ActorManager`, `SensorManager`, `EventBroadcaster`, and `Logger` lists to register the devices on your hub. Again, an example is provided below:

```cpp
#include "DeviceLoader.h"

/// @brief Creates a new Device Loader
/// @param RTC A pointer to the RTC object to use
DeviceLoader::DeviceLoader(ESP32Time* RTC) {
    rtc = RTC;
}

/// @brief Loads all receivers
/// @return True on success
bool DeviceLoader::LoadReceivers() {

    /******** Add event receivers and loggers here ********/
    
    Logger.addReceiver(&slogger);
    EventBroadcaster::addReceiver(&led);

    /******** End event receivers and loggers addition section ********/
    return true;
}

/// @brief Loads all sensor and actor devices
/// @return True on success
bool DeviceLoader::LoadDevices() {
    
    /******** Add senors and actors here ********/

    ActorManager::addActor(&output);
    SensorManager::addSensor(&analogInput);

    /******** End senor and actor addition section ********/
    return true;
}
```

#### Storage
By default, the device hub will use an onboard partition of the flash memory for file storage. Also by default, this partition is shrunk to the smallest size to maximize space for the firmware code. If you don't need the extra code storage space, you can increase the size of the file partition by commenting out or removing the below line from the `platformio.ini` file:

```ini
board_build.partitions = min_spiffs.csv
```

You can also use an SD or MMC card for storage instead, if you need a lot of file storage space. You can hook up an SD card via SPI or SDIO, or an MMC card via SDIO. To switch your storage, hook up the storage device to the correct bus/pins on your device hub, then change the code in the `setup()` function in the [`main.cpp`](https://github.com/FabricaIO/FabricaIO-esp32hub/blob/main/src/main.cpp) file shown below:

```cpp
// Start storage
if (!Storage::begin()) {
    EventBroadcaster::broadcastEvent(EventBroadcaster::Events::Error);
    Logger.println("Could not start storage");
    while(true);
}
```

For SPI, change that code to match the below example, replacing the `CIPO`, `COPI`, `SCK`, and `CS` with the appropriate pin numbers:

```cpp
// Start storage
if (!Storage::begin(CIPO, COPI, SCK, CS)) {
    EventBroadcaster::broadcastEvent(EventBroadcaster::Events::Error);
    Logger.println("Could not start storage");
    while(true);
}
```

For and SDIO interface, change it to the below example, again replacing the parameters with the appropriate pin numbers:

```cpp
// Start storage
if (!Storage::begin(CLK, CMD, D0, D1, D2, D3)) {
    EventBroadcaster::broadcastEvent(EventBroadcaster::Events::Error);
    Logger.println("Could not start storage");
    while(true);
}
```

Note that if you add or move an external storage device, no files will be transferred between the internal and external storage, you'll need to add all desired files from scratch.

### Upload Firmware
If this the first time uploading the firmware you'll need plug your ESP device into your computer via the USB port and use `Upload` arrow on the [PlatformIO toolbar](https://docs.platformio.org/en/latest/integration/ide/vscode.html#ide-vscode-toolbar). Otherwise, you can use the web interface to upload your firmware as documented [here]().

## Upload Web Interface
While not required, it's strongly recommended that you connect your device to a WiFi network following [these instructions](https://github.com/FabricaIO/FabricaIO-esp32hub/wiki/WiFi-and-Web-Interface#connecting-to-wifi) and upload the default web interface files as detailed in [these instructions](https://github.com/FabricaIO/FabricaIO-esp32hub/wiki/WiFi-and-Web-Interface#connecting-to-the-web-interface).