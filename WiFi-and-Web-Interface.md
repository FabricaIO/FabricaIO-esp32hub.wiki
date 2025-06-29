The Fabrica-IO device hub has a built-in web interface for controlling the device. This interface can be accessed in two ways, the default client mode with the hub as a WiFi client connected to a WiFi network, or by putting the hub in an AP mode where the hub will broadcast its own WiFi network that can be connected to. Both these modes, and the web interface, are discussed below, but client mode is assumed in most cases.
> [!TIP]
> It's recommended to use the hub in client mode when possible as it won't have access to an Internet connection in AP mode, and the automatic time setting from NTP or any automatic updates won't function.

# Connecting to WiFi
When you device hub is powered on for the first time, or if there isn't a WiFi network it recognizes to connect to in client mode, it will enter into an automatic WiFi configuration mode. Be patient, as it can take up to a minute after power on for the hub to enter this mode. In WiFi configuration mode, the hub will broadcast it's own WiFi network. You should connect to this network with your phone or computer, the default info is:

* WiFi name: `ESP32Hub_Config`
* WiFi password: `ESP32Hub`

Once connected, open a browser and go to the address `http://192.168.4.1` (a phone may open this page automatically). Here you will be prompted to connect your device to an existing WiFi network, and should do so.

> [!TIP]
> Modern devices will often "helpfully" disconnect from networks without internet access and reconnect to a known good network. You may need to temporarily disable auto-connect on any networks in the area to stay connected to the device hub. You may also need to disable your mobile data connection during this setup process.

(image here?)

Your Fabrica-IO hub will automatically reboot and should connect to the newly assigned network, if not, repeat this process.

# Connecting to the Web Interface
When in the default client mode, you can connect to the wen interface by opening a browser on a phone or computer on the same WiFi network as the hub and entering `http://fabricaio.local` into your browser's address bar, or entering the hub's IP address in the browser address bar. The easiest way to currently find your hub's IP address is to look for it in the log output (such as the Serial monitor). The hub's IP address will be broadcast to the log towards the end of the hub's startup process.

The web interface is password protected (this password should be changed as soon as possible). The default username and password are:

* Username: `Fabrica`
* Password: `Fabrica`

## Updating the Web Interface
The default interface has several options:

(image here?)

* `Upload`: This will upload the selected file to the web interface
* `Restore from Backup`: This will restore all files on the device from the selected JSON backup file
* `Update Firmware`: This will take you to the [firmware update](#updating-the-firmware) page
* `Reboot`: This will reboot the hub
* `Reset WiFi Settings`: This will clear any saved WiFi networks on the hub

To update the web interface, if desired, you should upload every file in the [`www`](https://github.com/FabricaIO/FabricaIO-esp32hub/tree/main/www) directory of this repository. Alternatively, you can restore a backup file you've created previously, or restore the [`Default-Web-Files.json`](https://github.com/FabricaIO/FabricaIO-esp32hub/blob/main/Default-Web-Files.json) backup file, which will load the default interface. Once done, you need to reboot the device to load the updated interface.

## Updating the Firmware
The ESP32 Hub as a build in firmware update page for OTA updates that should always be accessible when the device is connected to WiFi. It can be found at `/update` on the web interface. Once there, you can select a firmware file to flash your device with. Firmware files are produced whenever you compile code using the "Build" action on the [PlaformIO toolbar](https://docs.platformio.org/en/latest/integration/ide/vscode.html#platformio-toolbar). The firmware file will be found at `<project_directory>/.pio/build/<board_name>/firmware.bin`.
> [!NOTE]
> If you change your storage conflagration or partition map, you *must* update the firmware over USB, not using the web interface.