## Understanding the architecture

There are 3 components to Wall Monitor:

* **Desktop**- for viewing
* **Monitoring Service** - for monitoring
* **Agent** - optional, for accessing hardware or unexposed services

![Architecture](https://github.com/replaysMike/WallMonitor/assets/2531058/b9787e92-db52-47a1-914f-f4a13d729d9b)

### Desktop
The Desktop application is the only user interface for viewing your system state. It is essentially a dumb-terminal - it does not do any monitoring itself. You can have a single Desktop or multiple in different locations. Each Desktop will maintain a connection to one or more Monitoring Services and receive status events.

### Monitoring Service
Each Monitoring Service can connect directly to servers/devices, or it can connect to an Agent service installed on a server. It handles scheduling checking of servers and storing the state of each monitored device. You can have a single Monitoring Service or multiple if you wish to segment different locations or separate large groups of servers.

### Agent
The purpose of the Agent is to expose inaccessible data such as hardware information, processes, services, or firewalled applications. It is considered an optional part of the architecture - if you only need to monitor publicly accessible services such as ICMP, HTTPS and the like you don't need to install an Agent. Information transmitted between Monitoring Services and Agents can be encrypted for security purposes.

# Installation

Installation methods will depend on your choice of operating system for each of the 3 components. Before running, each of the applications will require configuration after installing.

## Desktop installation

>### Windows
>For Windows, select the [Desktop installation](https://github.com/replaysMike/WallMonitor) exe and run it on the computer you wish to use for display purposes.
>
>### Unix/OSX
>For Unix and OSX systems, you can install using apt or brew.
>
>Installing with apt
>```bash
>sudo apt-get install wallmonitor-desktop
>```
>
>Installing with brew
>```bash
>sudo brew install wallmonitor-desktop
>```

### Desktop Configuration

The configuration file `appsettings.json` needs to know what host/ip(s) your Monitoring Services are at, and some optional UI preferences.
See [Desktop Configuration](https://github.com/replaysMike/WallMonitor/wiki/Desktop-Configuration) for more details and examples.

## Monitoring Service installation

>### Windows
>For Windows, select the [Monitoring Service installation](https://github.com/replaysMike/WallMonitor) exe and run it on the computer(s) you will use for monitoring servers/services.
>
>### Unix/OSX
>For Unix and OSX systems, you can install using apt or brew.
>
>Installing with apt
>```bash
>sudo apt-get install wallmonitor-monitoringservice
>```
>
>Installing with brew
>```bash
>sudo brew install wallmonitor-monitoringservice
>```

### Monitoring Service Configuration

The configuration file `appsettings.json` will define all of the servers and services you want to monitor. By default, the Monitoring Service will scan for .json formatted files in the `Monitors\` sub-folder. Each server should have it's own configuration file which makes it easy to work with many servers. The `appsettings.json` configuration also has some settings for limiting connection access via IP address, enabling encryption, enabling email/sms notifications and choosing between TCP and UDP for sending events. If you have a license key, this configuration is where you will put it.

See [Monitoring Service Configuration](https://github.com/replaysMike/WallMonitor/wiki/Monitoring-Service-Configuration) for more details and examples.

## Agent installation

>### Windows
>For Windows, select the [Agent installation](https://github.com/replaysMike/WallMonitor) exe and run it on the computer you need to expose information on.
>
>### Unix/OSX
>For Unix and OSX systems, you can install using apt or brew.
>
>Installing with apt
>```bash
>sudo apt-get install wallmonitor-agent
>```
>
>Installing with brew
>```bash
>sudo brew install wallmonitor-agent
>```

### Agent Configuration

The configuration file `appsettings.json` doesn't need as much configuration, however if you wish to restrict access by IP or are using encryption you will need to enable it in the configuration. The Monitoring Service will send it's configuration to the Agent so it knows what monitoring services should be enabled.

See [Agent Configuration](https://github.com/replaysMike/WallMonitor/wiki/Agent-Configuration) for more details and examples.
