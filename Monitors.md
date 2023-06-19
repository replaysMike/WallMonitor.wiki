This page lists all of the monitors currently available. Each monitor requires it's own Configuration values, loaded by the [Monitoring Service](https://github.com/replaysMike/SystemMonitor/wiki/Monitoring-Service-Configuration).

# All Monitors


## TcpPort
>
>Description: Monitors that a specified TCP port is open.
>
>Configuration Example:
>
>```json
>{
>  "Port": 25
>}
>```
>
>#### Port
>`[int]` The port number to monitor.
>


## Smtp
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

## Process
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
>`[string]` The evaluation expression to indicate success. See [MatchType](https://github.com/replaysMike/SystemMonitor/wiki/MatchType)
>
>MatchType Variables: _Value_, _Threads_
>


## Pop3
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


## Plex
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




## NzbGet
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



## IpCamera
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



## Imap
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




## Icmp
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
>`[string]` The evaluation expression to indicate success. (optional) See [MatchType](https://github.com/replaysMike/SystemMonitor/wiki/MatchType)
>
>
>MatchType Variables: _Value_
>



## Https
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
>`[string]` The evaluation expression to indicate success. (optional) See [MatchType](https://github.com/replaysMike/SystemMonitor/wiki/MatchType)
>
>
>MatchType Variables: _HttpResponseCode_, _ResponseTime_
>



## Http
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
>`[string]` The evaluation expression to indicate success. (optional) See [MatchType](https://github.com/replaysMike/SystemMonitor/wiki/MatchType)
>
>
>MatchType Variables: _HttpResponseCode_, _ResponseTime_
>



## Dns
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
>`[string]` The evaluation expression to indicate success. (optional) See [MatchType](https://github.com/replaysMike/SystemMonitor/wiki/MatchType)
>
>MatchType Variables: _Values_, _Count_
>
> Values is represented as an array, so you can confirm the existence of all expected records matching the DNS record type.
>
> _Example_: "Count = 4 AND Values[0] = \"ns-1312.awsdns-36.org\" AND Values[1] = \"ns-1588.awsdns-06.co.uk\" AND Values[2] = \"ns-347.awsdns-43.com\" AND Values[3] = \"ns-992.awsdns-60.net\""
>



## Dlna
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


## SqlServer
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
>`[string]` The evaluation expression to indicate success. (optional) See [MatchType](https://github.com/replaysMike/SystemMonitor/wiki/MatchType)
>
>MatchType Variables: _Value_, _Count_
>



## MySqlServer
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
>`[string]` The evaluation expression to indicate success. (optional) See [MatchType](https://github.com/replaysMike/SystemMonitor/wiki/MatchType)
>
>MatchType Variables: _Value_, _Count_
>



## PostgresqlServer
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
>`[string]` The evaluation expression to indicate success. (optional) See [MatchType](https://github.com/replaysMike/SystemMonitor/wiki/MatchType)
>
>MatchType Variables: _Value_, _Count_
>



## OracleServer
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
>`[string]` The evaluation expression to indicate success. (optional) See [MatchType](https://github.com/replaysMike/SystemMonitor/wiki/MatchType)
>
>MatchType Variables: _Value_, _Count_
>



## RedisServer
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
