# Device Creation
Adding a new device to the Fabrica-IO platform is highly encouraged! This guide will help you create your new device and, if desired, submit it for review for inclusion in our official database.

## Best Practices
While these generally aren't hard-and-fast rules, these best practices should be observed when creating a device for Fabrica-IO.

### Serial Logging
All devices should _**not**_ use the Arduino `Serial`, or any other object, for providing debug or other information to the user. Instead, the `Logger` object should _**always**_ be used as a drop-in replacement. This should not be considered optional.

### Class Access Levels
It is _**strongly**_ recommended not to use `private` access but instead use `protected` for any internal class methods or parameters. This allows the device class to be easily inherited and extended, and for methods to be overwritten as needed by child classes. There are exceptions, but if unsure, use `protected`

### Avoid Code Duplication
Existing utility classes and methods should be used rather than reimplementing functionality. Be sure to review what features and utility classes are available. For instance, if you need to implement a webhook, the [Webhook](https://github.com/FabricaIO/util-Webhook) class should be used. Likewise, for accessing the current time on the device hub, the built-in static class `TimeInterface` should be used.

### Make Code Modular
For more complicated devices, think about if they can be broken out into several devices. For instance, to make an LED light that turns on and off with sunrise and sunset, it was broken out into a utility class that gets sunrise and sunset times, and an LED controller to control LEDs, and then combining those. This allows all the individual modules to be reused in other projects.

### Document Code
All code should be well documented and well commented. You can review the code and documentation in our [repositories](https://github.com/orgs/FabricaIO/repositories) for examples. Remember, these projects are meant to be shared, so make sure someone reading your code has a clear idea of what it does.

### Destructors
Since all device instances are created during boot, and should never be dynamically removed, destructors are not necessary in almost all cases. 

## Basic Structure
A device starts by inheriting one of several base classes that define what kind of device it is, and then should expand that general functionality to include the functionality of the specific device. Fabrica-IO devices rely heavily on inheritance and utility classes to extend this basic functionality in customizable ways. Every device starts as one of four base classes:
* A sensor: This device is used to record measurements of any kind.
* An actor: This device is used to perform a particular action. This action could be controlling some physical device like a motor, or a purely software action like recording data or triggering a webhook.
* An event receiver: This device receives events from the device hub, things like "The hub is starting up", "The hub is updating", or "There was an error". The event receiver can then react to these events to inform the user, like show a message on screen or change the color of an LED.
* A log receiver: This device receives logging messages from the system for debugging or informational purposes. It can then output these messages anywhere for the user to access, such as a serial monitor, a webhook, or a screen.


This guide will go through creating each of these devices one at a time.

> [!NOTE]
> There is a 5th class type, the utility class, which are used to add functionality to the other base classes but can't be used independently. This guide will only cover using utility devices, not creating them, as utilities are less formalized.

## Saving and Loading Configurations
Both sensor and actor classes also inherit from the `DeviceConfig` class which provides an interface for saving and loading any desired configurations of these devices. These configurations are optional, so you only need to worry about it if your device needs it. Still, if you'd like to implement a configuration, this will take you through the process, otherwise you can skip to the section on the relevant device you want to create.

The device configuration gives you access to four functions detailed below with examples from the [GenericAnalogInput](https://github.com/FabricaIO/sensor-GenericAnalogInput) device where appropriate:

### `saveConfig(String path, String contents)`
This function will save a configuration string `contents` to a file indicated by the full path in `path`. It returns a `true` on success, and is already implemented.

### `checkConfig(String path)`
This function will check if a configuration file, indicated by the full path `path`, exists and return a true or false based on if it exists or not, and is already implemented.

### `getConfig()`
This function should be implemented in the device such that it returns a valid JSON string of all the configurable options for the device.
```cpp
String GenericAnalogInput::getConfig() {
    // Allocate the JSON document
    JsonDocument doc;
    // Assign current values
    doc["Name"] = Description.name;
    doc["Pin"] = analog_config.Pin;
    doc["ADC_Voltage_mv"] = analog_config.ADC_Voltage_mv;
    doc["ADC_Resolution"] = analog_config.ADC_Resolution;
    doc["RollingAverage"] = analog_config.RollingAverage;
    doc["AverageSize"] = analog_config.AverageSize;

    // Create string to hold output
    String output;
    // Serialize to string
    serializeJson(doc, output);
    return output;
}
```

### `setConfig(String config, bool save)`
This function should be implemented in the device such that it updates the current config to match that provided by the JSON config string. Optionally, this updated configuration should be saved to non-volatile storage of some sort. It should return a `true` or `false` based on if it succeeds in updating/saving the configuration.
```cpp
bool GenericAnalogInput::setConfig(String config, bool save) {
    // Allocate the JSON document
      JsonDocument doc;
    // Deserialize file contents
    DeserializationError error = deserializeJson(doc, config);
    // Test if parsing succeeds.
    if (error) {
        Logger.print(F("Deserialization failed: "));
        Logger.println(error.f_str());
        return false;
    }
    // Assign loaded values
    Description.name = doc["Name"].as<String>();
    analog_config.Pin = doc["Pin"].as<int>();
    analog_config.ADC_Voltage_mv = doc["ADC_Voltage_mv"].as<int>();
    analog_config.ADC_Resolution = doc["ADC_Resolution"].as<int>();
    analog_config.RollingAverage = doc["RollingAverage"].as<bool>() ;
    analog_config.AverageSize = doc["AverageSize"].as<int>();

    if (save) {
        if (!saveConfig(config_path, config)) {
            return false;
        }
    }
    return configureInput();
}
```

### Constructor
All `actor` and `sensor` devices require a constructor used to set the device name (required as the first parameter) and any additional default values. Other devices may use a constructor, but it has no requirements. This is so that more than one of the same devices can be used on a hub without causing potential conflicts before the user can configure them.
> [!TIP]
> If more than one instance of the device can be attached at the same time, the constructor should allow for the setting of any potentially conflicting parameters (configuration file path, pin numbers to use, etc...) so there won't be any conflicts at boot. It's best practice to put configuration files for sensor devices in the `/settings/sen/` folder, and for actor devices in the `/settings/act/` folder.

```cpp
GenericAnalogInput::GenericAnalogInput(String Name, int Pin, String configFile) : Sensor(Name) {
    config_path = "/settings/sen/" + configFile;
    analog_config.Pin = Pin;
}
```

## Creating a Sensor
To create a sensor, first you need to inherit the sensor class, which has the following structure:
```cpp
/// @brief Possible results from a calibration call
enum calibration_response {
	error,
	done,
	next
};

/// @brief Holds the description of the sensor
struct {
	/// @brief The number of parameter this sensor measures
	int parameterQuantity;

	/// @brief The type of this sensor
	String type;

	/// @brief The name of this sensor
	String name;

	/// @brief The parameters being measured
	std::vector<String> parameters;

	/// @brief The units associated with each measurement parameter
	std::vector<String> units;

	/// @brief The version of the sensor code
	String version = "0.0.1";
} Description;

/// @brief Stores measured values
std::vector<double> values;

Sensor(String DeviceName);
virtual bool begin() = 0;
virtual bool takeMeasurement() = 0;
virtual std::tuple<Sensor::calibration_response, String> calibrate(int step);
```
The important things to note for right now are the `Description`, which you will use to describe the details of the sensor and is detailed below, the `values` vector which will store the results of any measurements, and the `begin`, `takeMeasurement`, and `calibrate` functions, which will be used to create the functionality for the sensor, and are described, with examples from [GenericAnalogInput](https://github.com/FabricaIO/sensor-GenericAnalogInput), further below.

### Description
* `parameterQuantity`: This value is the number of parameters the sensor measures
* `type`: This describes the type of sensor this is
* `name`: The is the name of the sensor
* `parameters`: This is a list of the names of parameters the sensor measures. This should be arranged in the same order as values are added to the `values` vector
* `units`: This is a list of units that correspond to each measured parameter in the `parameters` list
* `id`: The id number of the sensor
* `version`: This is a version string for the code for this sensor

### `begin()`
This function is required, and is used to do any required setup or initialization for the sensor, including loading any saved configuration options. Will return a `true` or `false` based on if this setup succeeds or not.
```cpp
bool GenericAnalogInput::begin() {
    // Set description
    Description.type = "analog input";
    Description.parameterQuantity = 1;
    Description.parameters = {"Analog Signal", "ADC Reading"};
    Description.units = {"mv", "raw"};
    values.resize(Description.parameterQuantity);
    bool result = false;
    // Check if config exists
    if (!checkConfig(config_path)) {
        // Set defaults
        analog_config.ADC_Voltage_mv = 3300;
        analog_config.ADC_Resolution = 4096;
        analog_config.RollingAverage = false;
        analog_config.AverageSize = 5;
        return saveConfig(config_path, getConfig());
    } else {
        // Load settings
        return setConfig(Storage::readFile(config_path), false);
    }
}
```

### `takeMeasurement()`
This function should take any measurements from the sensor and store them the `values` vector.
```cpp
bool GenericAnalogInput::takeMeasurement() {
    values[0] = analogToMV(getAnalogValue(analog_config.RollingAverage));
    return true;
}
```

### `calibrate(int step)`
This function is optional and is used to run and calibration routines on the sensor. The `step` integer indicating which step in the calibration process should be performed, and a response should be a pair of values, one containing a string of text with a response or instructions for the user, and one containing a calibration response of one of thee options:

0. `error`: Indicates there was an error in the calibration process.
1. `done`: Indicates that the calibration was completed successfully.
2. `next`: Indicates that the current calibration step was completed successfully and the device is ready for the next step.

The example below comes from the [DFSoilMoisture](https://github.com/FabricaIO/sensor-DFSoilMoisture) sensor.
```cpp
DFSoilMoisture::calibrate(int step) {
    Logger.println("Calibrating soil moisture sensor, step " + String(step));
    std::tuple<Sensor::calibration_response, String> response;
    int new_value;
    switch (step) {
        case 0:
            response = { Sensor::calibration_response::next, "Ensure sensor is completely dry, then click next." };
            break;
        case 1:
            new_value = getAnalogValue(false);
            for (int i = 0; i < 9; i++) {
                int temp_value = getAnalogValue(false);
                new_value = temp_value < new_value ? temp_value : new_value;
                delay(50);
            }
            add_config.AirValue = new_value;
            Logger.println("New air value: " + String(add_config.AirValue));
            response = { Sensor::calibration_response::next, "Submerge sensor in water to indicated max line, then click next." };
            break;
        case 2:
            new_value = getAnalogValue(false);
            for (int i = 0; i < 9; i++) {
                int temp_value = getAnalogValue(false);
                new_value = temp_value > new_value ? temp_value : new_value;
                delay(50);
            }
            add_config.WaterValue = new_value;
            Logger.println("New water value: " + String(add_config.WaterValue));
            if (saveConfig(config_path, getConfig())) {
                response = { Sensor::calibration_response::done, "Calibration successful" };
            } else {
                response = { Sensor::calibration_response::error, "Couldn't save new configuration" };
            }
            break;
        default:
        response = { Sensor::calibration_response::error, "No such calibration step: " + String(step) };
        break;
    }
    return response;
}
```
## Creating an Actor
To create an actor, first you need to inherit the actor class, which has the following structure:
```cpp
/// @brief Holds the description of the device
struct {
    /// @brief The number of actions this device can perform
    int actionQuantity;

    /// @brief The type of device this is
    String type;

    /// @brief The name of this device
    String name;
    
    /// @brief Contains of map of actions this device can perform and their ID numbers. Actor names must contain only alphanumeric and underscores, and contain at least one letter
    std::map<String, int> actions;

    /// @brief The version of the actor code
    String version = "0.0.1";
} Description;

Actor(String DeviceName);
virtual bool begin() = 0;
virtual std::pair<bool, String> receiveAction(const int action, const String& payload = "");
```
The important things to note for right now are the `Description`, which you will use to describe the details of the actor and is detailed below, and the `begin` and `receiveAction` functions, which will be used to create the functionality for the actor, and are described, with examples from [GenericOutput](https://github.com/FabricaIO/actor-GenericOutput), further below.

### Description
* `actionQuantity`: This value is the number of actions the device can perform
* `type`: This describes the type of actor this is
* `actions`: This is a map that maps the name of each available action to an ID number for that action
* `version`: This is a version string for the code for this actor

### `begin()`
This function is required, and is used to do any required setup or initialization for the actor, including loading any saved configuration options. Will return a `true` or `false` based on if this setup succeeds or not.
```cpp
bool GenericOutput::begin() {
    // Set description
    Description.actionQuantity = 1;
    Description.type = "output";
    Description.actions = {{"state", 0}};
    bool result = false;
    // Create settings directory if necessary
    if (!checkConfig(config_path)) {
        // Set defaults
        return saveConfig(config_path, getConfig());
    } else {
        // Load settings
        return setConfig(Storage::readFile(config_path), false);
    }
}
```

### `receiveAction(const int action, const String& payload)`
This function is used to receive a request to perform an action, with `action` being the action ID to perform, and the `payload` is a (optionally JSON) string of data to be used by the action. This function should return a pair of values with the second being a response message, and the first being a `true` or 'false`, with the 'true' indicating the response string is JSON formatted.
```cpp
/// @brief Receives a action
/// @param action The action to process (only option is 0 for set output)
/// @param payload A 0 or 1 to set the pin low or high
/// @return JSON response with OK
std::pair<bool, String> GenericOutput::receiveAction(const int action, const String& payload) {
    if (action == 0) {
        digitalWrite(output_config.Pin, payload.toInt());
    }    
    return { true, R"({"Response": "OK"})" };
}
```

## Creating a Log Receiver
To create a log receiver, first you need to inherit the log receiver class, which has the following structure:
```cpp
struct {
    /// @brief The name of the receiver
    String name;
    
    /// @brief The code version of this receiver
    String version = "0.01";
} Description;

virtual bool begin();
virtual bool receiveMessage(String message) = 0;
virtual bool receiveMessage(char message) = 0;
```

The important things to note for right now are the `Description`, which you will use to describe the details of the receiver and is detailed below, and the `begin` and `receiveMessage` functions, which will be used to create the functionality for the receiver, and are described, with examples from [SerialLogger](https://github.com/FabricaIO/logreceiver-SerialLogger), further below.

### Description
* `name`: The is the name of the receiver
* `version`: This is a version string for the code for this receiver

### `begin()`
This function is optional, and is used to do any required setup or initialization for the receiver. Will return a `true` or `false` based on if this setup succeeds or not.
```cpp
bool SerialLogger::begin() {
    Description.name = "Serial Logger";
    Description.version = "0.8";
    serial->begin(baud);
    return true;
}
```

### `receiveMessage(String message)` and `receiveMessage(char message)`
This function, or rather pair of functions, receive the log messages as either a `String` or a `char` and output them in the desired manner. It should return `true` on success or `false` otherwise.
```cpp
bool SerialLogger::receiveMessage(char message) {
    serial->print(message);
    return true;
}

bool SerialLogger::receiveMessage(String message) {
    serial->print(message);
    return true;
}
```

## Create an Event Receiver
To create an event receiver, first you need to inherit the event receiver class, which has the following structure:
```cpp
struct {
    /// @brief The name of the receiver
    String name;
    
    /// @brief The code version of this receiver
    String version = "0.01";
} Description;

virtual bool begin();
virtual bool receiveEvent(int event) = 0;
```

The important things to note for right now are the `Description`, which you will use to describe the details of the receiver and is detailed below, and the `begin` and `receiveEvent` functions, which will be used to create the functionality for the receiver, and are described, with examples from [LEDIndicator](https://github.com/FabricaIO/eventreceiver-LEDIndicator), further below.

### Description
* `name`: The is the name of the receiver
* `version`: This is a version string for the code for this receiver

### `begin()`
This function is optional, and is used to do any required setup or initialization for the receiver. Will return a `true` or `false` based on if this setup succeeds or not.
```cpp
bool LEDIndicator::begin() {
    Description.name = "LED Indicator";
    Description.version = "0.8";
    // Start LEDs
    if (rgb) {
        leds.begin();
        leds.fill(); // Clear LEDs
        leds.show();
    } else {
        pinMode(led_pin, OUTPUT);
        digitalWrite(led_pin, LOW);
    }
    return true;
}
```

### `receiveEvent(int event)`
The function is used to receive, and react to, an event indicated by `event`. The types are events are described in the [EventBroadcaster](https://github.com/FabricaIO/FabricaIO-esp32hub/blob/main/lib/EventBroadcaster/src/EventBroadcaster.h) class, and outlined below:
```cpp
enum Events { Clear, Running, Ready, Starting, WifiConfig, Updating, Rebooting, Error };
```

0. `Clear`: Indicates that the previous event should be cleared if necessary
1. `Running`: Indicates that the automation (periodic tasks) are currently running
2. `Ready`: Indicates that the senor hub has started successfully
3. `Starting`: Indicates that the sensor hub is starting up
4. `WifiConfig`: Indicates the the sensor hub has been put into WiFi configuration mode and is ready for setup
5. `Updating`: Indicates that the sensor hub is in the process of updating
6. `Rebooting`: Indicates that the sensor hub has been told to reboot and is, or will shortly, be doing so
7. `Error`: Indicates an error has occurred

An example of an implementation is given below:
```cpp
bool LEDIndicator::receiveEvent(int event) {
    if (rgb) {
        leds.fill(color_map[(event]);
        leds.show();
    } else {
        for (int i = 0; i < event; i++) {
            digitalWrite(led_pin, HIGH);
            delay (250);
            digitalWrite(led_pin, LOW);
            delay (250);
        }
    }
    return true;
}
```

## Utility Classes
Once you have a base device working, an advanced feature is the ability to extend its functionality through utility classes. Utility classes can be used to add functionality to a device. There are generally two types or utility classes: Built-in, and external. Built-in utility classes are always available and should be inherited by any device wishing to implement that functionality, examples of how to use these utility classes are detailed below. The built-in utility classes are:

* [PeriodicTask](https://github.com/FabricaIO/FabricaIO-esp32hub/tree/main/lib/PeriodicTask/src): Let's devices register tasks to be run at regular intervals
* [DeviceConfig](https://github.com/FabricaIO/FabricaIO-esp32hub/tree/main/lib/DeviceConfig/src): Let's devices load and save user configurable options

>[!TIP]
>The DeviceConfig class is already included by default with all sensors and actors as described [above](https://github.com/FabricaIO/FabricaIO-esp32hub/wiki/Adding-a-New-Device/_edit#saving-and-loading-configurations), so it won't be covered here.

External utility classes are optionally included in a hub's code when needed; they should not be inherited but instead composed by being instantiated in a device class to access their functionality. Examples of external utility classes include:

* [Webhook](https://github.com/FabricaIO/util-Webhook): Provides an easy way for devices to make webhook calls.
* [ParameterGetter](https://github.com/FabricaIO/util-ParameterGetter): Provides an easy way for devices to check the value of one or more sensor parameters. This is often combined with the [PeriodicTask](https://github.com/FabricaIO/FabricaIO-esp32hub/tree/main/lib/PeriodicTask/src) functionality.
* [ActionTrigger](https://github.com/FabricaIO/util-ActionTrigger): Provides as easy way for devices to trigger an action on another device. Often combined with ParameterGetter and/or PeriodicTask to create automations.

It is _**strongly recommended**_ to create a base device that does the bare minimum to function before creating additional devices that inherit that base device and add in these utility classes as needed. This allows devices to easily be maintained, while also granting them the flexibility to have their functionality easily customized. As an example, the below [automatic pump](https://github.com/FabricaIO/actor-DFAutoPeristalticPump) takes the base [peristaltic pump](https://github.com/FabricaIO/actor-DFPeristalticPump) and extends it with both periodic task and parameter trigger functionality:
>[!CAUTION]
>The below code is just an example structure, for the most up to date version, and to see the the actual implementation, please visit its repository [here](https://github.com/FabricaIO/actor-DFAutoPeristalticPump).
```cpp
class DFAutoPeristalticPump : public DFPeristalticPump, public PeriodicTask {
	protected:
		/// @brief Additional settings required
		struct {
			/// @brief Threshold below which to deliver a dose
			int threshold;

			/// @brief If the pump should activate on a low reading
			bool activeLow;

			/// @brief Enable the automatic triggering of the pump
			bool autoEnabled;
		} add_config;
		
		/// @brief Used to track desired parameters 
		ParameterGetter trigger;

		JsonDocument addAdditionalConfig();
	public:
		DFAutoPeristalticPump(String Name, int Pin, String ConfigFile = "DFAutoPump.json");
		bool begin();
		void runTask(long elapsed);
		String getConfig();
		bool setConfig(String config, bool save);
};
```
## Library.json File
Each device (excluding utility classes) also needs to be accompanied by a `library.json` file in a particular folder structure in order to be used by the Fabrica-IO App. The typical folder structure should be, at minimum, as follows:
```ascii
<repo-folder-name>
  ├─ src
  │   ├─ <device-name>.h
  │   ├─ <device-name>.cpp
  ├─ library.json
```
The `library.json` file is an extension of the PlatformIO standard, and can include any of the standard PlatformIO option as described [here](https://docs.platformio.org/en/latest/manifests/library-json/index.html). You should include at the very least the `name`, `version`, `description`, `repository`, `dependencies`, and `frameworks` properties. In addition, these custom Fabrica-IO properties should also be included:
* `fabrica-io`: Root object for the rest of the properties
* `name`: Name of the device
* `type`: The device type, `0` for Sensor, `1` for Actor, `2` for EventReceiver, and `3` for LogReceiver
* `category`: Category string for the device
* `libname`: The name of the library class
* `includes`: An array of strings to use for header files. Generally should be the name of the device's class, but can include other library header files if needed. See the example below.
* `description`: String description of the device
* `constructor`: This is an array of of constructor arrays, each is an array of parameters accepted by the constructors of the device library. Those constructor arrays are described with the following:
    * `name`: The name of the parameter
    * `type`: The C++ type of the parameter
    * `description`: The description of the parameter
    * `default`: The default value of the parameter

>[!NOTE]
> The mandatory first constructor parameter `Name` is implied and not included in the `library.json` file.

An example of the full `library.json` file for the [DFCO2Sensor](https://github.com/FabricaIO/sensor-DFCO2Sensor) is given below. It implements these constructors:
```cpp
// User hardware serial
DFCO2Sensor(String Name, HardwareSerial* SerialPort, int RX_Pin = 16, int TX_Pin = 17);

// Use software serial
DFCO2Sensor(String Name, int RX_Pin, int TX_pin);
```
And here is the `library.json` file:
```json
{
  "name": "sensor-DFCO2Sensor",
  "version": "0.5.0",
  "description": "UART CO2 sensor",
  "keywords": "Fabrica-IO, sensor, co2, uart",
  "repository": {
    "type": "git",
    "url": "https://github.com/FabricaIO/sensor-DFCO2Sensor.git"
  },
  "authors": [
    {
      "name": "Sam Groveman",
      "email": "groveman@fabrica-io.com",
      "url": "https://github.com/FabricaIO"
    }
  ],
  "dependencies": {
    "EspSoftwareSerial": "plerup/EspSoftwareSerial@^8.2.0"
  },
  "license": "GPLv3",
  "homepage": "https://github.com/FabricaIO",
  "frameworks": "arduino",
  "platforms": "*",
  "fabricaio": {
    "name": "CO2Sensor",
    "type": 0,
    "category": "gas sensor",
    "libname": "DFCO2Sensor",
    "includes": [
      "DFCO2Sensor"
    ],
    "description": "UART CO2 sensor",
    "constructor": [
      [
        {
          "name": "SerialPort",
          "type": "HardwareSerial*",
          "description": "The serial port to use",
          "default": ""
        },
        {
          "name": "RX_Pin",
          "type": "int",
          "description": "The RX pin to use",
          "default": "16"
        },
        {
          "name": "TX_Pin",
          "type": "int",
          "description": "The TX pin to use",
          "default": "17"
        }
      ],
      [
        {
          "name": "RX_Pin",
          "type": "int",
          "description": "The RX pin to use",
          "default": ""
        },
        {
          "name": "TX_Pin",
          "type": "int",
          "description": "The TX pin to use",
          "default": ""
        }
      ]
    ]
  }
}
```