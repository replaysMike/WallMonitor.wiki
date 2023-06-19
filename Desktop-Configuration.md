Desktop configuration is required after installation to specify the location of one or more Monitoring Services you want to connect to.

Configuration uses JSON formatted files. It is located in the installation folder of the SystemMonitor Desktop application, named `appsettings.json`. On Windows the default location is `C:\Program Files\SystemMonitor.Desktop\appsettings.json`.

Example configuration:

```json
{
  "Configuration": {
    "MonitorHosts": [
      {
        "Name": "Localhost",
        "Endpoint": "tcp://127.0.0.1:3600",
        "OrderId": 1,
        "EncryptionKey": ""
      },
      {
        "Name": "ROCINANTE",
        "Endpoint": "udp://@239.0.0.2:1235",
        "OrderId": 2,
        "EncryptionKey": ""
      }
    ],
    "OrderBy": "DefinedByService",
    "OrderDirection": "Ascending",
    "Size": "Normal",
    "AudioAlerts": true,
    "ProgressiveAudio": true,
    "MaxAudioAlertLevel": "Normal",
    "CyclePages": true,
    "CycleInterval": "00:00:10"
  }
}
```

### MonitorHosts
`[array]` An array of MonitorHost objects.

* `Name` - the display name of the monitoring service. Will be displayed if the monitoring service is unreachable.
* `Endpoint` - the protocol, address and port where the Monitoring Service is installed. This must match the configured settings on the Monitoring Service as well.
  * _Examples:_ 
    * `tcp://127.0.0.1:3600` for TCP
    * `udp://@239.0.0.1:1234` for UDP Multicast. 
* `OrderId` - the order in which to display servers handled by this service.
* `EncryptionKey` - a unique passphrase to use as the encryption key for all monitoring traffic. Must be configured with the same value on the Monitoring Service as well.

### OrderBy
`[string]` Defines how servers are ordered in the UI.

Valid values:
* `DefinedByService` - displays servers in the same order defined by the Monitoring Service. (_default_)
* `DisplayName` - order by the server's display name.
* `HostName` - order by the server's host name.

### OrderDirection
`[string]` The sort order.

Valid values:
* `Ascending` - order in ascending order. (_default_)
* `Descending` - order in descending order.

### Size
`[string]` The initial display zoom-level of the UI which dictates how many servers are fit on a page.

Valid values:
* `Small` - small zoom level.
* `Normal` - normal zoom level. (_default_)
* `Large` - large zoom level.
* `Huge` - huge zoom level.

### AudioAlerts
`[bool]` True to enable audio alerts

### ProgressiveAudio
`[bool]` True to enable progressive audio that gets louder/more obnoxious when more alerts are triggered

### MaxAudioAlertLevel
`[string]` Set the max audio alert type when ProgressiveAudio is enabled. For example, if `Obnoxious` is specified, alerts will start at `Quiet` and progressively get louder until it reaches the `Obnoxious` level alerts.

Valid values:
* `Quiet` - quiet alerts.
* `Normal` - normal alerts. (_default_)
* `Obnoxious` - obnoxious alerts, the loudest.

### CyclePages
`[bool]` True to automatically cycle between pages.

### CycleInterval
`[timespan]` The interval in which to automatically cycle between pages, in the format HH:MM:SS.

_Default: 00:00:10_ (10 seconds)
