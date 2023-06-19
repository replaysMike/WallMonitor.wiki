## Understanding the architecture

There are 3 components to SystemMonitor:

* **Desktop**- for viewing
* **Monitoring Service** - for monitoring
* **Agent** - for accessing hardware or unexposed services

![Architecture](https://github.com/replaysMike/SystemMonitor/assets/2531058/c491e883-1b69-4cd2-b19c-ebd1fae85667)

### Desktop
The Desktop application is the only user interface for viewing your system state. It is essentially a dumb-terminal - it does not do any monitoring itself. You can have a single Desktop or multiple in different locations. Each Desktop will maintain a connection to one or more Monitoring Services and receive status events.

### Monitoring Service
Each Monitoring Service can connect directly to servers/devices, or it can connect to an Agent service installed on a server. It handles scheduling checking of servers and storing the state of each monitored device. You can have a single Monitoring Service or multiple if you wish to segment different locations or separate large groups of servers.

### Agent
The purpose of the Agent is to expose inaccessible data such as hardware information, processes, services, or firewalled applications. It is considered an optional part of the architecture - if you only need to monitor publicly accessible services such as ICMP, HTTPS and the like you don't need to install an Agent. Information transmitted between Monitoring Services and Agents can be encrypted for security purposes.

# Installation

## Desktop installation

Choose the appropriate download for your operating system. 

### Windows
For Windows, select the [Desktop installation](https://github.com/replaysMike/SystemMonitor) exe and run it on the computer you wish to use for display purposes.

### Unix/OSX
For Unix and OSX systems, you can install using apt or brew.

Installing with apt
```
sudo apt-get install systemmonitor-desktop
```

Installing with brew
```
sudo brew install systemmonitor-desktop
```
