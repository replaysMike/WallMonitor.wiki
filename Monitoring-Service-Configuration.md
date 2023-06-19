Monitoring Service configuration is required after installation to specify all of the servers, services you wish to monitor. You can also optionally configure Email, SMS and SNMP notifications.

Configuration uses JSON formatted files. It is located in the installation folder of the SystemMonitor Monitoring Service application, named `appsettings.json`. On Windows the default location is `C:\Program Files\SystemMonitor.MonitoringService\appsettings.json`.

Example (full) configuration:

```json
 "Configuration": {
    "MaxThreads": 10,
    "Endpoint": "tcp://127.0.0.1:3600",
    "StaggerServices": true,
    "Services": [ /*loaded from file system*/ ],
    "AllowFrom": [ "192.168.1.0/24" ],
    "Notifications": {
      "Email": {
        "Enabled": true,
        "Recipients": [
          {
            "Priority": 1,
            "Recipient": "user1@example.com"
          },
          {
            "Priority": 5,
            "Recipient": "user2@example.com"
          }
        ],
        "EscalationInterval": "00:30:00",
        "MinAlertInterval": "00:05:00",
        "EmailProvider": "Smtp",
        "Timeout": "00:00:05",
        "FromEmailAddress": "no-reply@systemmonitor.net",
        "FromEmailName": "System Monitor",
        "ReplyToEmailAddress": "no-reply@systemmonitor.net",
        "SmtpServer": "127.0.0.1",
        "Port": 25,
        "SmtpUsername": "",
        "SmtpPassword": "",
        "AwsSesConfiguration": {
          "AwsRegion": "us-west-1",
          "CredentialsType": "Basic",
          "Credentials": {
            "ProfileName": "",
            "AccessKey": "",
            "SecretKey": ""
          }
        }
      },
      "Sms": {
        "Enabled": true,
        "Recipients": [
          {
            "Priority": 1,
            "Recipient": "5555551212"
          }
        ],
        "EscalationInterval": "00:30:00",
        "MinAlertInterval": "00:05:00",
        "AccountSid": "##EXAMPLE##",
        "AuthToken": "##EXAMPLE##",
        "FromPhoneNumber": "+15555551212"
      },
      "Snmp": {
        "Enabled": true,
        "Version": "V3",
        "ManagementServer": "127.0.0.1",
        "Port": 162,
        "Community": "public",
        "Oid": "1.3.6.1.6.3.1.1.5",
        "Username": "",
        "AuthenticationPassword": "",
        "PrivacyPassword": "",
        "AuthenticationAlgorithm": "None",
        "PrivacyModeAlgorithm": "None",
        "SnmpV3EngineId": ""
      }
    },
    "EncryptionKey": "",
    "LicenseKey": ""
  }
}
```

### MaxThreads
`[int]` The maximum number of threads to use for scheduling.

_Default: 10_

### Endpoint
`[string]` The protocol, address and port for the server to transmit on. This must match the configured settings on the Desktop as well.
* _Examples:_ 
  * `tcp://127.0.0.1:3600` for TCP
  * `udp://@239.0.0.1:1234` for UDP Multicast. 

### StaggerServices
`[bool]` True to randomly stagger the checking of services on startup so servers don't get flooded by checks all at once.

_Default: true_

### Services
`[array]` The array of service configurations. Normally you can leave this empty, as it is preferred to create a separate file for each server/host you wish to monitor. Individual configurations should be stored in the `/Monitors` folder with a .json file extension.

### AllowFrom
`[array]` An array of strings indicating IP Addresses or CIDR subnets to allow connections from. See [CIDR Notation](https://docs.netgate.com/pfsense/en/latest/network/cidr.html)

* _Examples:_ 
  * `192.168.1.0/24`
  * `192.168.1.55` 
  * `192.168.1.0/16`

### Notifications
`[object]` Notifications configuration specifies how notifications are sent (if required). There are 3 options for notifications: Email, SMS and SNMP.

#### Email
`[object]` Email configuration.

##### Enabled
`[bool]` True to enable email notifications.

##### Recipients
`[array]` List of email recipients indicating the email address and priority of the recipients. Multiple priorities can be specified. Priorities start with the lowest number, and will be escalated to the next group by priority number after the `EscalationInterval` has elapsed.

###### Priority
`[int]` The priority group number. Lower priorities will be notified first.

###### Recipient
`[string]` The email address to notify.

##### EscalationInterval
`[timespan]` Specify interval to escalate to the next recipient. If a service has been down for longer than this interval, it will trigger notifications to the next priority level recipient until it reaches the last priority level specified. Format: HH:MM:SS

_Default: 00:30:00_ (30 minutes)

##### MinAlertInterval
`[timespan]` specify the minimum interval which the recipient will be alerted. A value of 5 minutes would indicate a recipient will only be notified once every 5 minutes, not every service check. Format: HH:MM:SS

_Default: 00:05:00_ (5 minutes)

##### EmailProvider
`[string]` The email provider to use.

Valid values:
* `Smtp` - SMTP (_default_)
* `AwsSes` - Amazon/AWS Simple Email Service
