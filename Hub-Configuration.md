Here is a list of all the configuration options available on the device hub with a brief explanation of each.

## tasksEnabled
This enables or disables the global task loop that runs any actors with periodic tasks. Also, before the tasks are run fresh measurements are also taken on every sensor, so this can also be sued to update sensor measurements regularly.

## period
This is the time, in milliseconds, that the task loop waits before running the loop again. The minimum value the task loop will run at is 100 ms, any value set below this is ignored in favor of 100.

> [!NOTE]
> The task loop period delay is applied after all tasks have finished running. So if a task takes 2 seconds to complete, the task loop will have an effective period of 2 seconds plus the period value.

## webUsername
This is the username needed to access the web interface and API. The default value is `Fabrica`.

## webPassword
This is the password needed to access the web interface and API. the default value is `Fabrica`.

## useNTP
This enables, to disables, regularly syncing the time of the device hub via NPT. This only works if the device is in [station](#wificlient) mode and has access to the internet

## ntpUpdatePeriod
This is the time interval, in minutes, between each NTP update. The device hub will also attempt to update the time during boot.

## ntpServer1, ntpServer2, ntpServer3
These are the address names or IP addresses of the NTP servers the device hub will attempt to use when syncing the time. `ntpServer1` has hte highest priority.

## gmtOffset
This is the timezone offset, in seconds, of the device from GMT. This should be the offset in standard time, for daylight savings time see below.

## daylightOffset
This is the number of seconds to adjust the time when daylight savings time is active. For example, a value of `3600` will adjust the clock forward one hour for daylight savings time.

## WiFiClient
This controls whether the device hub will act as a WiFi client to connect to a known WiFi nentwork (station mode) or broadcast its own WiFi network (access point mode). This requires a reboot to take effect.

## configSSID
This the SSID (WiFi network name) that the hub will broadcast when the hub cannot find a known network to connect to, or when it's in [access point](#wificlient) mode.

## configPW
This is the password for the WiFi network broadcast when the hub cannot find a known network to connect to, or when it's in [access point](#wificlient) mode.

## hostname
This is the hostname of the device hub on the network, and is also the name used for mDNS. So a value of `fabricaio` will have an mDNS address of `http://fabricaio.local`. This requires a reboot to take effect.

## mdns
This enables, or disables, the device hub using mDNS to advertise its address using its hostname. This requires a reboot to take effect.

## useDigestAuth
By default the web interface and API us [HTTP basic auth](https://en.wikipedia.org/wiki/Basic_access_authentication), enable this to switch to using [HTTP digest auth](https://en.wikipedia.org/wiki/Digest_access_authentication) for the web interface and API. Digest auth is significantly more secure than basic auth, but it is more complicated to use and less widely supported. Digest auth will also generate approximately twice as many HTTP requests per call as basic auth. A better option is to put the device hub behind a reverse proxy with HTTPS configured. Changing this setting requires a reboot to take effect.

> [!WARNING]
> The OTA option on the [Fabrica-IO desktop app](https://github.com/FabricaIO/FabricaIO-App) does not support updating a device using digest auth. If you want to perform an OTA update of a device hub from the Fabrica-IO app, you must first switch it to using basic auth.