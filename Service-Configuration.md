A service configuration file defines all of the services to monitor for a single server/host. Each server that will be monitored should have it's own json configuration file placed in the `/Monitors` folder with a .json file extension, located in the installation folder of the Monitoring Service. On Windows, the default location is `C:\Program Files\SystemMonitor.MonitoringService\Monitors`. When the Monitoring Service starts up it will scan this folder for configuration files.

Example configuration:

```json
{
  "DisplayName": "Google",
  "HostName": "google.com",
  "Ip": "",
  "Enabled": true,
  "OrderId": 7,
  "ImageTheme": 1,
  "ImageSize": 2,
  "Monitors": [
    {
      "DisplayName": "ICMP",
      "Monitor": "Icmp",
      "Timeout": "00:00:05",
      "Attempts": 1,
      "Enabled": true,
      "Notify": false,
      // Schedule as an Interval (00:00:00) OR extended chrontab format (sec min hour day month dayofweek). Example: 0/30 0 0 0 0 0 for every 30 seconds.
      "Schedule": "00:00:10",
      "Configuration": {
        // monitor specific configuration
      }
    }
  ]
}
```

### DisplayName
`[string]` The display name of the server. As the name suggests, this will be displayed in the UI.

### HostName
`[string]` The dns host name of the server. This is optional if `Ip` is specified. Specifying `Ip` instead prevents host name dns lookups.

### Ip
`[string]` The IP address of the server. This is optional if `HostName` is specified.

### Enabled
`[bool]` True to enable monitoring of this server and it's services. Disabled servers will appear in the UI as being grayed out.

### OrderId
`[int]` The order id to display the server as in the UI, if the UI is configured to respect the order specified here. Does not affect monitoring.

### ImageTheme
`[int]` The UI image theme to use, choosing which sprite type to display. Valid values: `[1-4]`

### ImageSize
`[int]` The UI image size to use, roughly equating to the number of server U's to display. Valid values: `[1-3]`

### Monitors
`[array]` The list of monitors to enable for this server. A monitor selects which monitor will be used to query a service. [Click here](https://github.com/replaysMike/SystemMonitor/wiki/Monitors) for a full list of available monitors. Note that depending on the Monitor used, it will have it's own specific configuration under the Monitors' `Configuration` section.

#### DisplayName
`[string] The text to display in the UI as the name of the service/monitor.

#### Monitor
`[string] The name of the monitor module to use for monitoring. See [Monitors](https://github.com/replaysMike/SystemMonitor/wiki/Monitors)

#### Timeout
`[timespan]` The timeout value for the monitor. _Default: `00:00:05`_ (5 seconds)

#### Attempts
`[int]` The number of attempts that must fail before the service is considered as being in the DOWN state. _Default: `1`_

#### Enabled
`[bool]` True to enable this monitor. Disabled monitors will be displayed as grayed out in the UI.

#### Notify
`[bool]` True to enable notification messages (Email, SMS, SNMP) for this service. _Default: `true`_

### Schedule
`[string]` The interval in which to schedule checking of this service. The interval can be specified either as a `timespan` (HH:MM:SS) or in Chrontab format (`0/30 0 0 0 0 0` = check every 30 seconds).

### Configuration
`[object]` The specific configuration for the monitor. See the [documentation](https://github.com/replaysMike/SystemMonitor/wiki/Monitors) for the monitor you are configuring as each monitor has it's own requirements.