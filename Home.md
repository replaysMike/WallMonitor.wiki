# Welcome to the Wall Monitor wiki!

Wall Monitor is a graphical open-source network monitoring application that is cross-platform. It was designed to accommodate wall based or multiple displays used for centralized monitoring of many servers & services.

## Screenshots

![image](https://github.com/replaysMike/WallMonitor/assets/2531058/746a06c8-1abd-49fb-85ff-ea8a86987e6f)

Figure 1. Multi-server and service state monitoring graphically displayed


![image](https://github.com/replaysMike/WallMonitor/assets/2531058/52ddc59d-978f-42e6-8ea4-c09ae368e089)

Figure 2. Servers and services state are clearly indicated

## Features at a glance

* Animated UI displays many device types, multiple pages and notifications designed for full screen or windowed use
* Graphing
* Monitor common protocols such as TCP, UDP and ICMP services
* Application level monitoring (HTTPS, DNS, SMTP, POP3, IMAP, Databases, Processes, IP Cameras, Plex, NZBGet, DLNA etc)
* Hardware level monitoring (CPU, Memory, Disk, Queue lengths)
* Display and monitoring services are separated to allow for many remote displays
* Distribute multiple monitoring services
* Notifications via email (SMTP & AWS SES), SMS, SNMP Traps
* Audio alerts
* Support for both Windows & Unix operating systems
* SDK to write highly customized monitors

## Getting Started

See the [Getting Started Wiki](https://github.com/replaysMike/WallMonitor/wiki/Getting-Started) which explains the architecture and how to configure each application.

* There are 3 applications: Desktop, Monitoring Service, and Agent.
* [Download the latest release](https://github.com/replaysMike/WallMonitor/releases) for your platform.
* Configure the `appsettings.json` for the [Desktop](https://github.com/replaysMike/WallMonitor/wiki/Desktop-Configuration), [Monitoring Service](https://github.com/replaysMike/WallMonitor/wiki/Monitoring-Service-Configuration), and optionally the [Agent](https://github.com/replaysMike/WallMonitor/wiki/Agent-Configuration)

## Monitors currently supported

There are many built-in monitors that come with Wall Monitor. If you feel an important monitor is missing, create a [Feature Request](https://github.com/replaysMike/WallMonitor/issues) or contribute by submitting a pull-request.

* TcpPort
* Udp Multicast & Unicast message monitoring
* Http & Https
* Icmp
* Dns
* Smtp
* Imap
* Pop3
* IpCamera (RTSP, SIP, MQTT)
* Process monitoring (Windows & Unix)
* Plex
* DLNA
* NzbGet
* SqlServer
* MySql
* Postgresql
* Oracle
* Redis
* Windows WMI Queries
* Windows Services
* Windows Performance Counters
* CPU
* Memory
* Disk

## Configuring

See [Getting Started](https://github.com/replaysMike/WallMonitor/wiki/GettingStarted)

## Q & A

How many servers/services are supported?
>
> In the free version up to 8 servers or 30 services are allowed for personal use. Licenses are available for commercial use or to extend it up to an unlimited amount depending on your needs.

Can I display on both Windows and Unix operating systems?
>
> Yes! Wall Monitor uses cross-platform graphics and sound support as long as the Desktop application is run in a windowed environment.

How can I access hardware information such as CPU/Memory/Disk remotely?
>
> You can install the Wall Monitor Agent on the target machine to allow monitoring services to query information.

Is Wall Monitor secure?
>
> Wall Monitor's proprietary protocol has optional support for encryption of the monitoring traffic. Simply provide an encryption key passphrase and all messaging will be encrypted using AES256.
