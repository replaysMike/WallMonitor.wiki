Match Type is a configuration parameter passed to a [Monitor](https://github.com/replaysMike/SystemMonitor/wiki/Monitors) that is evaluated as an expression to determine if a Monitor should be considered in UP or DOWN state. In some monitors this isn't required as the state is obvious to determine - such as a port being reachable or not. However in certain types of Monitors that involve querying data you can specify how you would like to evaluate the UP state.

Match Type expressions are simple boolean expressions that can be combined with supported values specified in the documentation as `MatchType Variables`. 

## Example 1:

The [Sql Server Monitor](https://github.com/replaysMike/SystemMonitor/wiki/Monitors#sqlserver) defines two _MatchType Variables_: `HttpResponseCode`, and `Count`.

Take the following [Sql Server Monitor](https://github.com/replaysMike/SystemMonitor/wiki/Monitors#sqlserver) example configuration:

```json
{
  "DisplayName": "Reports",
  "Monitor": "SqlServer",
  "Timeout": "00:00:05",
  "Enabled": true,
  "Notify": true,
  "Attempts": 1,
  "Schedule": "00:00:05",
  "Configuration": {
    "ConnectionString": "Server=localhost;Database=Binner;Trusted_Connection=True;TrustServerCertificate=True;Integrated Security=True;",
    "Query": "SELECT SUM(DailyRevenue) FROM Reports ORDER BY DateCreated DESC",
    "MatchType": "Value > 0 OR Count = 0"
  }
},
```

The `MatchType` has two conditions specified: The scalar value `SUM(DailyRevenue)` must be equal to a value greater than 0, or the number of records must be equal to 0 in order to be considered in the UP state.

## Example 2:

The [Http Monitor](https://github.com/replaysMike/SystemMonitor/wiki/Monitors#http) defines two _MatchType Variables_: `HttpResponseCode`, and `ResponseTime`.

Take the following [Http Monitor](https://github.com/replaysMike/SystemMonitor/wiki/Monitors#http) example configuration:

```json
{
  "DisplayName": "Website",
  "Monitor": "Http",
  "Timeout": "00:00:05",
  "Enabled": true,
  "Notify": true,
  "Attempts": 1,
  "Schedule": "00:00:05",
  "Configuration": {
    "Url": "https://example.com",
    "Port": 80,
    "MatchType": "HttpResponseCode >= 200 AND HttpResponseCode < 400 AND ResponseTime < 1000"
  }
},
```

The `MatchType` has two conditions specified: The HttpResponseCode must be any value between 200 (OK) and less than 400 (Bad Request), and the ResponseTime must be less than 1000ms in order to be considered in the UP state.