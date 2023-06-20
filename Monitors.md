This page lists all of the monitors currently available. Each monitor requires it's own Configuration values, loaded by the [Monitoring Service](https://github.com/replaysMike/SystemMonitor/wiki/Monitoring-Service-Configuration).

# All Monitors

## Protocol Monitors

### TcpPort
>
>Category: Protocol
>
>Description: Monitors that a specified TCP port is open.
>
>Configuration Example:
>
>```json
>{
>  "Port": 25,
>  "MatchType": "StartsWith(Data, \"0x010\") AND ResponseTime < TimeoutMilliseconds",
>  "TimeoutMilliseconds": 5000
>}
>```
>
>#### Port
>`[int]` The port number to monitor.
>
>#### TimeoutMilliseconds
>`[int]` The timeout in milliseconds to wait for a TCP packet. (optional) _Default: 8000_
>
>#### MatchType
>`[string]` The evaluation expression to indicate success. (optional) See [Match-Type-Expressions](https://github.com/replaysMike/SystemMonitor/wiki/Match-Type-Expressions)
>
>MatchType Variables: _ResponseTime_, _TimeoutMilliseconds_, _Data_
>



### UdpMulticast
>
>Category: Protocol
>
>Description: Monitors that a specified UDP multicast stream is receiving packets.
>
>Configuration Example:
>
>```json
>{
>  "Uri": "udp://@239.0.0.2:1235",
>  "MatchType": "StartsWith(Data, \"0x010\") AND ResponseTime < TimeoutMilliseconds",
>  "TimeoutMilliseconds": 5000
>}
>```
>
>#### Uri
>`[string]` The UDP multicast address to monitor. Example: `udp://@239.0.0.2:1235`
>
>#### TimeoutMilliseconds
>`[int]` The timeout in milliseconds to wait for a UDP packet. (optional) _Default: 8000_
>
>#### MatchType
>`[string]` The evaluation expression to indicate success. (optional) See [Match-Type-Expressions](https://github.com/replaysMike/SystemMonitor/wiki/Match-Type-Expressions)
>
>MatchType Variables: _ResponseTime_, _TimeoutMilliseconds_, _Data_
>

## Application Monitors

### Smtp
>
>Category: Application
>
>Description: Monitors SMTP service response and accessibility.
>
>Limitations: Only PLAIN auth is currently suppported.
>
>Configuration Example:
>
>```json
>{
>  "Hostname": "smtp.example.com",
>  "Port": 25,
>  "Username": "myauthuser@example.com",
>  "Password": "myauthpassword",
>  "Tls": true
>}
>```
>
>#### Hostname
>`[string]` The host name or IP Address of the SMTP server, if different than the parent server. (optional)
>
>#### Port
>`[int]` The port number of the SMTP server. (optional) _Default: 25_
>
>#### Username
>`[string]` The username if the SMTP server requires user authentication. (optional)
>
>#### Password
>`[string]` The password if the SMTP server requires user authentication. (optional)
>
>#### Tls
>`[bool]` True to use TLS. (optional) _Default: false_
>

### Process
>
>Category: Application
>
>Description: Monitors existence of a running process executable.
>
>Configuration Example:
>
>```json
>{
>  "Process": "explorer.exe",
>  "MatchType": "Value > 0"
>}
>```
>
>#### Process
>`[string]` The name of the process.
>
>#### MatchType
>`[string]` The evaluation expression to indicate success. See [Match-Type-Expressions](https://github.com/replaysMike/SystemMonitor/wiki/Match-Type-Expressions)
>
>MatchType Variables: _Value_, _Threads_
>


### Pop3
>
>Description: Monitors POP3 service response and accessibility.
>
>Configuration Example:
>
>```json
>{
>  "Port": 110,
>  "Username": "user1@example.com"
>  "Password": "mypassword"
>}
>```
>
>#### Port
>`[int]` The port number of the POP3 server. (optional) _Default: 110_
>
>#### Username
>`[string]` The POP3 account username/email
>
>#### Password
>`[string]` The account password
>



### Plex
>
>Category: Application
>
>Description: Monitors Plex service response.
>
>Configuration Example:
>
>```json
>{
>  "Url": "",
>  "Port": 32400,
>  "Headers": [""]
>  "Body": ""
>}
>```
>
>#### Url
>`[string]` The url of the Plex server, if different from parent service. (optional)
>
>
>#### Port
>`[int]` The port number of the Plex server. (optional) _Default: 32400_
>
>#### Headers
>`[object]` Additional headers to include. (optional)
>
>#### Body
>`[string]` HTML Body to include in the request. (optional)
>




### NzbGet
>
>Category: Application
>
>Description: Monitors NzbGet server state.
>
>Configuration Example:
>
>```json
>{
>  "Url": "",
>  "Port": 32400,
>  "Username": "",
>  "Password": "",
>  "UserAgent": "",
>  "Headers": [""]
>  "Body": ""
>}
>```
>
>#### Url
>`[string]` The url of the NzbGet server, if different from parent service. (optional)
>
>#### Port
>`[int]` The port number of the NzbGet server. (optional) _Default: 6789_
>
>#### Username
>`[string]` Admin access username (if enabled). (optional)
>
>#### Password
>`[string]` Admin access password (if enabled). (optional)
>
>#### UserAgent
>`[string]` UserAgent to use for request. (optional)
>
>#### Headers
>`[object]` Additional headers to include. (optional)
>
>#### Body
>`[string]` HTML Body to include in the request. (optional)
>



### IpCamera
>
>Description: Monitors an IpCamera stream state.
>
>Configuration Example:
>
>```json
>{
>  "Uri": "",
>  "Port": 554,
>  "Protocol": "Rtsp",
>  "Username": "",
>  "Password": "",
>  "UserAgent": "",
>}
>```
>
>#### Uri
>`[string]` The uri of the IP Camera server, if different from parent service. (optional)
>
>#### Port
>`[int]` The port number of the ip camera. Different protocols will have different port numbers. Rtsp=554, Sip=5060, Mqtt=1883 or 8883 (optional) _Default: 554_
>
>#### Protocol
>`[string]` The protocol to use. Valid values: Rtsp, Sip, Mqtt
>
>#### Username
>`[string]` Access username (if enabled). (optional)
>
>#### Password
>`[string]` Access password (if enabled). (optional)
>
>#### UserAgent
>`[string]` UserAgent to use for request. (optional)
>



### Imap
>
>Category: Application
>
>Description: Monitors IMAP email service availability.
>
>Configuration Example:
>
>```json
>{
>  "Port": 993,
>  "Username": "",
>  "Password": "",
>  "AllowAnyCertificate": true,
>  "AllowNameMismatch": true,
>  "Protocol": "Tls12"
>}
>```
>
>#### Port
>`[int]` The port number of the service. (optional) _Default: 993_
>
>#### Protocol
>`[string]` The Ssl protocol to use. Valid values: "None", "Tls11", "Tls12", "Tls13"
>
>#### Username
>`[string]` The account username/email.
>
>#### Password
>`[string]` The account password.
>
>#### AllowAnyCertificate
>`[bool]` True to allow any certificate, ignoring SSL certificate errors (overriding AllowNameMismatch).
>
>#### AllowNameMismatch
>`[bool]` True to allow certificate name mismatch.
>




### Icmp
>
>Description: Monitors ICMP echo response time and availability.
>
>Configuration Example:
>
>```json
>{
>  "MatchType": "Value < 1000",
>}
>```
>#### MatchType
>`[string]` The evaluation expression to indicate success. (optional) See [Match-Type-Expressions](https://github.com/replaysMike/SystemMonitor/wiki/Match-Type-Expressions)
>
>
>MatchType Variables: _Value_
>



### Https
>
>Category: Application
>
>Description: Monitors HTTPS service response and certificate status.
>
>Configuration Example:
>
>```json
>{
>  "Url": "",
>  "Port": 443,
>  "ResolveUrl": false,
>  "Method": "GET",
>  "UserAgent": "",
>  "Headers": [""]
>  "Body": ""
>  "AllowAnyCertificate": true,
>  "AllowNameMismatch": true,
>  "Protocol": "Tls12",
>  "MatchType": "HttpResponseCode >= 200 AND HttpResponseCode < 400",
>}
>```
>
>#### Url
>`[string]` The url and path of the server, if different from parent service. (optional)
>
>#### Port
>`[int]` The port number of the https server. (optional) _Default: 443_
>
>#### ResolveUrl
>`[bool]` True to force resolving of the Url to an Ip Address. (optional)
>
>#### Method
>`[string]` The HTTP method to use for the request. (optional) _Default: "GET"_
>
>#### UserAgent
>`[string]` UserAgent to use for request. (optional)
>
>#### Headers
>`[object]` Additional headers to include. (optional)
>
>#### Body
>`[string]` HTML Body to include in the request. (optional)
>
>#### Protocol
>`[string]` The Ssl protocol to use. Valid values: "None", "Tls11", "Tls12", "Tls13"
>
>#### AllowAnyCertificate
>`[bool]` True to allow any certificate, ignoring SSL certificate errors (overriding AllowNameMismatch).
>
>#### AllowNameMismatch
>`[bool]` True to allow certificate name mismatch.
>
>#### MatchType
>`[string]` The evaluation expression to indicate success. (optional) [Match-Type-Expressions](https://github.com/replaysMike/SystemMonitor/wiki/Match-Type-Expressions)
>
>
>MatchType Variables: _HttpResponseCode_, _ResponseTime_
>



### Http
>
>Category: Application
>
>Description: Monitors HTTP service response.
>
>Configuration Example:
>
>```json
>{
>  "Url": "",
>  "Port": 80,
>  "ResolveUrl": false,
>  "Method": "GET",
>  "UserAgent": "",
>  "Headers": [""]
>  "Body": ""
>  "MatchType": "HttpResponseCode >= 200 AND HttpResponseCode < 400",
>}
>```
>
>#### Url
>`[string]` The url and path of the server, if different from parent service. (optional)
>
>#### Port
>`[int]` The port number of the http server. (optional) _Default: 80_
>
>#### ResolveUrl
>`[bool]` True to force resolving of the Url to an Ip Address. (optional)
>
>#### Method
>`[string]` The HTTP method to use for the request. (optional) _Default: "GET"_
>
>#### UserAgent
>`[string]` UserAgent to use for request. (optional)
>
>#### Headers
>`[object]` Additional headers to include. (optional)
>
>#### Body
>`[string]` HTML Body to include in the request. (optional)
>
>#### MatchType
>`[string]` The evaluation expression to indicate success. (optional) See [Match-Type-Expressions](https://github.com/replaysMike/SystemMonitor/wiki/Match-Type-Expressions)
>
>
>MatchType Variables: _HttpResponseCode_, _ResponseTime_
>



### Dns
>
>Category: Application
>
>Description: Monitors DNS service query response.
>
>Configuration Example:
>
>```json
>{
>  "Host": "",
>  "Type": "A",
>  "MatchType": "HttpResponseCode >= 200 AND HttpResponseCode < 400",
>}
>```
>
>#### Host
>`[string]` The url and path of the server, if different from parent service. (optional)
>
>#### Type
>`[string]` The type of DNS record to query. Valid values: "A", "SOA", "NS", "MX", _Default: "A"_
>
>#### MatchType
>`[string]` The evaluation expression to indicate success. (optional) See [Match-Type-Expressions](https://github.com/replaysMike/SystemMonitor/wiki/Match-Type-Expressions)
>
>MatchType Variables: _Values_, _Count_
>
> Values is represented as an array, so you can confirm the existence of all expected records matching the DNS record type.
>
> _Example_: "Count = 4 AND Values[0] = \"ns-1312.awsdns-36.org\" AND Values[1] = \"ns-1588.awsdns-06.co.uk\" AND Values[2] = \"ns-347.awsdns-43.com\" AND Values[3] = \"ns-992.awsdns-60.net\""
>



### Dlna
>
>Category: Application
>
>Description: Monitors DLNA/UPnP server response.
>
>Configuration Example:
>
>```json
>{
>  "Url": "",
>  "Port": 32469,
>  "Method": "GET",
>  "UserAgent": "",
>  "Headers": [""]
>  "Body": ""
>}
>```
>
>#### Url
>`[string]` The url and path of the server, if different from parent service. (optional)
>
>#### Port
>`[int]` The port number of the Dlna server. (optional) _Default: 32469_
>
>#### Method
>`[string]` The HTTP method to use for the request. (optional) _Default: "GET"_
>
>#### UserAgent
>`[string]` UserAgent to use for request. (optional)
>
>#### Headers
>`[object]` Additional headers to include. (optional)
>
>#### Body
>`[string]` HTML Body to include in the request. (optional)
>


## Database Monitors

### SqlServer
>
>Category: Databases
>
>Description: Monitors SqlServer database with optional query execution.
>
>Configuration Example:
>
>```json
>{
>  "ConnectionString": "",
>  "Query": "SELECT COUNT(*) FROM MyTable",
>  "MatchType": "Value > 0"
>}
>```
>
>#### ConnectionString
>`[string]` The url and path of the server, if different from parent service. (optional)
>
>#### Query
>`[string]` A Sql query to execute. A query should either return a scalar value such as a count or single numeric value, or a record set that can be counted. (optional)
>
>#### MatchType
>`[string]` The evaluation expression to indicate success. (optional) See [Match-Type-Expressions](https://github.com/replaysMike/SystemMonitor/wiki/Match-Type-Expressions)
>
>MatchType Variables: _Value_, _Count_
>



### MySqlServer
>
>Category: Databases
>
>Description: Monitors MySql/MariaDb database with optional query execution.
>
>Configuration Example:
>
>```json
>{
>  "ConnectionString": "",
>  "Query": "SELECT COUNT(*) FROM mytable",
>  "MatchType": "Value > 0"
>}
>```
>
>#### ConnectionString
>`[string]` The url and path of the server, if different from parent service. (optional)
>
>#### Query
>`[string]` A Sql query to execute. A query should either return a scalar value such as a count or single numeric value, or a record set that can be counted. (optional)
>
>#### MatchType
>`[string]` The evaluation expression to indicate success. (optional) See [Match-Type-Expressions](https://github.com/replaysMike/SystemMonitor/wiki/Match-Type-Expressions)
>
>MatchType Variables: _Value_, _Count_
>



### PostgresqlServer
>
>Category: Databases
>
>Description: Monitors Postgresql database with optional query execution.
>
>Configuration Example:
>
>```json
>{
>  "ConnectionString": "",
>  "Query": "SELECT COUNT(*) FROM mytable",
>  "MatchType": "Value > 0"
>}
>```
>
>#### ConnectionString
>`[string]` The url and path of the server, if different from parent service. (optional)
>
>#### Query
>`[string]` A Sql query to execute. A query should either return a scalar value such as a count or single numeric value, or a record set that can be counted. (optional)
>
>#### MatchType
>`[string]` The evaluation expression to indicate success. (optional) See [Match-Type-Expressions](https://github.com/replaysMike/SystemMonitor/wiki/Match-Type-Expressions)
>
>MatchType Variables: _Value_, _Count_
>



### OracleServer
>
>Category: Databases
>
>Description: Monitors Oracle database with optional query execution.
>
>Configuration Example:
>
>```json
>{
>  "ConnectionString": "",
>  "Query": "SELECT COUNT(*) FROM mytable",
>  "MatchType": "Value > 0"
>}
>```
>
>#### ConnectionString
>`[string]` The url and path of the server, if different from parent service. (optional)
>
>#### Query
>`[string]` A Sql query to execute. A query should either return a scalar value such as a count or single numeric value, or a record set that can be counted. (optional)
>
>#### MatchType
>`[string]` The evaluation expression to indicate success. (optional) See [Match-Type-Expressions](https://github.com/replaysMike/SystemMonitor/wiki/Match-Type-Expressions)
>
>MatchType Variables: _Value_, _Count_
>



### RedisServer
>
>Category: Databases
>
>Description: Monitors Redis database with optional query execution.
>
>Configuration Example:
>
>```json
>{
>  "Endpoint": "localhost:12000",
>}
>```
>
>#### Endpoint
>`[string]` The full endpoint address of the server.
>


## Windows-only Monitors

## PerformanceCounter
>
>Category: Windows
>
>Description: Monitors performance counter value.
>
>Configuration Example:
>
>```json
>{
>  "Category": "Processor",
>  "Counter": "% Processor Time",
>  "Instance": "_Total",
>  "Range": "_Total",
>  "Scale": 1.0,
>  "MatchType": "Value < 90",
>}
>```
>
>#### Category
>`[string]` The performance counter category name. _Default: "Processor"_
>
>#### Counter
>`[string]` The performance counter name. _Default: "% Processor Time"_
>
>#### Instance
>`[string]` The performance counter Instance name. (optional) _Default: "_Total"_
>
>#### Range
>`[string]` Indicate the expected range of values of the counter. For example, a percentage could have a range of 0-100.0. (optional)
>
>#### Scale
>`[double]` A value that can be used to scale the value measured by the counter. _Default: 1.0_
>
>#### MatchType
>`[string]` The evaluation expression to indicate success. (optional) See [Match-Type-Expressions](https://github.com/replaysMike/SystemMonitor/wiki/Match-Type-Expressions)
>
>MatchType Variables: _Value_
>



### WindowsCpu
>
>Category: Windows
>
>Description: Monitors CPU usage on Windows only. It is preferred to alternatively use an Agent monitor with a CPU instrument for multi-platform support.
>
>Configuration Example:
>
>```json
>{
>  "Username": "",
>  "Password": "",
>  "Domain": "",
>  "SampleMode": "Average",
>  "MatchType": "Value < 0.8",
>}
>```
>
>#### Username
>`[string]` The username to access the WMI performance data.
>
>#### Password
>`[string]` The password to access the WMI performance data.
>
>#### Domain
>`[string]` The Windows domain to access the WMI performance data.
>
>#### SampleMode
>`[string]` The sample mode to use. Valid values: "Average", "SingleCore"
>
>#### MatchType
>`[string]` The evaluation expression to indicate success. (optional) See [Match-Type-Expressions](https://github.com/replaysMike/SystemMonitor/wiki/Match-Type-Expressions)
>
>MatchType Variables: _Value_
>



### WindowsService
>
>Category: Windows
>
>Description: Monitors service state on Windows only. It is preferred to alternatively use an Agent monitor with a Process Instrument for multi-platform support.
>
>Configuration Example:
>
>```json
>{
>  "Service": "W3SVC",
>  "Username": "",
>  "Password": "",
>  "Domain": ""
>}
>```
>
>#### Service
>`[string]` The name of the service.
>
>#### Username
>`[string]` The username to access the service controller.
>
>#### Password
>`[string]` The password to access the service controller.
>
>#### Domain
>`[string]` The Windows domain to access the service controller.
>



### Wmi
>
>Category: Windows
>
>Description: Monitors WMI (Windows Management Instrumentation) query response.
>
>Configuration Example:
>
>```json
>{
>  "Query": "SELECT * FROM Win32_PerfFormattedData_PerfOS_Processor",
>  "Username": "",
>  "Password": "",
>  "Domain": "",
>  "Scale": 1.0,
>  "Units": "Value",
>  "MatchType": "Value < 90",
>}
>```
>
>#### Query
>`[string]` The performance counter category name. _Default: "Processor"_
>
>#### Username
>`[string]` The username to access the WMI performance data.
>
>#### Password
>`[string]` The password to access the WMI performance data.
>
>#### Domain
>`[string]` The Windows domain to access the WMI performance data.
>
>#### Scale
>`[double]` A value that can be used to scale the value measured by the counter. _Default: 1.0_
>
>#### Units
>`[string]` The units in which to display the value in the UI. Valid values: "Auto", "Value", "Time", "Bytes", "Kb", "Mb", "Gb", "Tb", "Pb"
>
>#### MatchType
>`[string]` The evaluation expression to indicate success. (optional) See [Match-Type-Expressions](https://github.com/replaysMike/SystemMonitor/wiki/Match-Type-Expressions)
>
>MatchType Variables: _Value_, _Count_
>


## Special Monitors

### Agent
>
>Category: Special
>
>Description: Monitors multiple hardware instruments or monitors on a remote agent service.
>
>Configuration Example: (more details available at [Agent Configuration](https://github.com/replaysMike/SystemMonitor/wiki/AgentConfiguration))
>
>```json
>{
>  "Instrument": "DiskAvailable",
>  "Argument": "C",
>  "Range": "0-DiskInstalled",
>  "Units": "Gb",
>}
>```
>
>#### Instrument
>`[string]` A hardware instrument to monitor, or any other Monitor name excluding "Agent".
>
> _Supported Hardware Instruments_: "CPU", "MemoryAvailable", "MemoryInstalled", "DiskAvailable", "DiskInstalled", "Process"
>
>#### Argument
>`[string]` An argument to pass to the instrument. In the case of the "DiskAvailable" instrument, this would be the drive letter.
>
>#### Range
>`[string]` Override the default range. Example: "0-MemoryInstalled", or "0-DiskInstalled", "0-1.0" would be valid instrument ranges.
>
>#### Units
>`[string]` Override the default units in which to display the value in the UI. Valid values: "Auto", "Value", "Time", "Bytes", "Kb", "Mb", "Gb", "Tb", "Pb"
>
