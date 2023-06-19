## Description

An Agent monitor is considered a special monitor in that it routes messages from an Agent service for multiple hardware instruments (CPU, Memory, Disk, running Processes) as well as Monitors (HTTPS, Databases etc). When installing a remote Agent you gain access to hardware and services that may normally be blocked by firewall rules.

When a Monitoring Service starts up that has Agents configured, it first determines which hosts have agents installed and sets up tunneled connections to those agents. This allows for efficient and low-bandwidth communication between monitoring services and agents with many services being monitored.

In order to connect to an Agent, you would add the "Agent" Monitor and specify the name of the underlying monitor or hardware instrument as an "Instrument".

### Example 1:

Here we show a server/host configuration that defines 2 agent services to be monitored. Other options have been removed for brevity of the example.

```json
{
  "DisplayName": "Server1",
  "Ip": "192.168.1.33",
  // note: here we specify the TCP port number used to connect to the Agent
  "Port": 3500,
  "Enabled": true,
  "Monitors": [
    {
      // the label displayed in the UI
      "DisplayName": "CPU%",
      // specify we want to use the special Agent monitor
      "Monitor": "Agent",
      "Enabled": true,
      "Configuration": {
        // Instrument specifies the CPU hardware instrument
        "Instrument": "CPU",
        "MatchType": "Value < 0.80"
      }
    },
    {
      // the label displayed in the UI
      "DisplayName": "PageFaults",
      // specify we want to use the special Agent monitor
      "Monitor": "Agent",
      "Enabled": true,
      "Configuration": {
        // Instrument specifies the PerformanceCounter Monitor
        "Instrument": "PerformanceCounter",
        "Category": "Memory",
        "Counter": "Page Faults/sec",
        "Instance": "",
        "MatchType": "Value < 200000",
        "Scale": 1
      }
    }
  ]
}
```

There are several items to note. 
1. A `Port` number is specified for the parent server at IP "192.168.1.33", which is the IP and Port the Agent service is configured to listen on.
2. The monitor name is always `Agent` as it is the monitor that handles communication between the monitoring service and agent service.
3. The `Instrument` specifies either the name of a hardware instrument, or the name of a [Monitor](https://github.com/replaysMike/SystemMonitor/wiki/Monitors).


### Example 2:

Here we show 3 hardware instruments that normally would not be easily accessible from a remote server.

```json
{
  "DisplayName": "Server2",
  "Ip": "192.168.1.35",
  // note: here we specify the TCP port number used to connect to the Agent
  "Port": 3500,
  "Enabled": true,
  "Monitors": [
    {
      "DisplayName": "Mem Free",
      "Monitor": "Agent",
      "Timeout": "00:00:05",
      "Attempts": 5,
      "Enabled": true,
      "Notify": false,
      "Schedule": "00:00:05",
      "Configuration": {
        "Instrument": "MemoryAvailable",
        "Range": "0-MemoryInstalled",
        "Units": "GB",
        "MatchType": "Value > 100000000"
      }
    },
    {
      "DisplayName": "C:",
      "Monitor": "Agent",
      "Timeout": "00:00:05",
      "Attempts": 2,
      "Enabled": true,
      "Notify": false,
      "Schedule": "00:00:05",
      "Configuration": {
        "Instrument": "DiskAvailable",
        "Argument": "C:",
        "Range": "0-DiskInstalled",
        "Units": "GB",
        "MatchType": "Value > 100000000"
      }
    },
    {
      "DisplayName": "SqlServer",
      "Monitor": "Agent",
      "Timeout": "00:00:05",
      "Attempts": 1,
      "Enabled": true,
      "Notify": true,
      "Schedule": "00:00:05",
      "Configuration": {
        "Instrument": "Process",
        "Name": "sqlservr.exe"
      }
    },
  ]
}
```

There are several items to note. 
1. Three different hardware instruments were specified: `MemoryAvailable`, `DiskAvailable`, and `Process`.
2. In the `DiskAvailable` instrument, we pass an `Argument` to tell the instrument which drive to monitor.
3. In the `Process` instrument, we monitor for the existence of a running executable named `sqlservr.exe`, and want to send [configured notifications](https://github.com/replaysMike/SystemMonitor/wiki/Monitoring-Service-Configuration#notifications) for any failures.

## Encryption

Communication between an Agent and a Monitoring Service can be encrypted using AES-256 simply by setting the `EncryptionKey` property on both services. The encryption key must be the same between any Monitoring Service and Agent it connects to. See [Encryption Support](https://github.com/replaysMike/SystemMonitor/wiki/EncryptionSupport) for more details.