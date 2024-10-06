# Device Creation
Adding a new device to the Fabrica-IO platform is highly encouraged! This guide will help you create your new device and, if desired, submit it for review for inclusion in our official database.

## Basic Structure
A device starts by inheriting one of several base classes that define what kind of device it is, and then should expand that general functionality to include the functionality of the specific device. Fabrica-IO devices rely heavily on inheritance and utility classes to extend this basic functionality in customizable ways. Every device starts as one of four base classes:
* A sensor: This device is used to record measurements of any kind.
* An actor: This device is used to perform a particular action. This action could be controlling some physical device like a motor, or a purely software action like recording data or triggering a webhook.
* An event receiver: This device receives events from the device hub, things like "The hub is starting up", "The hub is updating", or "There was an error". The event receiver can then react to these events to inform the user, like show a message on screen or change the color of an LED.
* A log receiver: This device receives logging messages from the system for debugging or informational purposes. It can then output these messages anywhere for the user to access, such as a serial monitor, a webhook, or a screen.

This guide go creating each of these devices one at a time.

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
    analog_config.Pin = doc["Pin"].as<int>();
    analog_config.ADC_Voltage_mv = doc["ADC_Voltage_mv"].as<int>();
    analog_config.ADC_Resolution = doc["ADC_Resolution"].as<int>();
    analog_config.RollingAverage = doc["RollingAverage"].as<bool>() ;
    analog_config.AverageSize = doc["AverageSize"].as<int>();

    if (save) {
        if (!saveConfig(config_path, getConfig())) {
            return false;
        }
    }
    return configureInput();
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

	/// @brief The ID of this sensor
	int id;

	/// @brief The version of the sensor code
	String version = "0.0.1";
} Description;

/// @brief Stores measured values
std::vector<double> values;

virtual bool begin();
virtual bool takeMeasurement();
virtual std::tuple<Sensor::calibration_response, String> calibrate(int step);
```
The important things to note for right now are the `Description`, which you will use to describe the details of the sensor and is detailed below, the `values` vector which will store the results of any measurements, and the `begin`, `takeMeasurement`, and `calibrate` functions, which will be used to create the functionality for the sensor, and are described, with examples from [GenericAnalogInput](https://github.com/FabricaIO/sensor-GenericAnalogInput), further below.

### Description
* `parameterQuantity`: This value is the number of parameters the sensor measures
* `type`: This describes the type of sensor this is.
* `name`: The is the name of the sensor
* `parameters`: This is a list of the names of parameters the sensor measures. This should be arranged in the same order as values are added to the `values` vector.
* `units`: This is a list of units that correspond to each measured parameter in the `parameters` list.
* `id`: The id number of the sensor
* `version`: This is a version string for the code for this sensor.

### `begin()`
This function is optional, and is used to do any required setup or initialization for the sensor, including loading any saved configuration options. Will return a `true` or `false` based on if this setup succeeds or not.
```cpp
bool GenericAnalogInput::begin() {
    // Set description
    Description.type = "analog input";
    Description.name = "Generic Analog Input";
    Description.id = 0;
    Description.parameterQuantity = 1;
    Description.parameters = {"Analog Signal"};
    Description.units = {"mv"};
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
This function is optional and is used to run and calibration routines on the sensor. The `step` integer indicated which step in the calibration process should be performed, and a response should be a pair of values, one containing a string of text with a response or instructions for the user, and one containing a calibration response of one of thee options:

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