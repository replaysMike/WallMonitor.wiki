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
