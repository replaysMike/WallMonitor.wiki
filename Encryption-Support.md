Communication between Monitoring Services, Agents and Desktops can be encrypted if your monitoring is transmitted over open networks.

Setting the `EncryptionKey` to a randomly generated key/passphrase of your choice on all services will enable AES-256 encryption on the communication protocol.

It is recommended that `EncryptionKey` values be at least 32 characters in length. Shorter values will be padded with zeros which makes your key slightly less secure. [CodeIgniter keys generated from this online tool](https://randomkeygen.com) is handy for quickly generating keys.

## Using Different Keys

It is important that the `EncryptionKey` value matches for components that are communicating with each other. It is possible to use different key/passphrases for each Monitoring Service, but care must be taken that the correct keys are used when configuring each Desktop => Monitoring Service => Agent connection pipeline.

For example, a Desktop application may connect to multiple Monitoring Services:

#### Desktop appsettings.json
```json
{
  "Configuration": {
    "MonitorHosts": [
      {
        "Name": "MonitorService1",
        "Endpoint": "tcp://192.168.1.100:3600",
        "EncryptionKey": "koP655x07rFssLM2Uj38piEWRbapa1X9"
      },
      {
        "Name": "MonitorService2",
        "Endpoint": "tcp://192.168.1.200:3600",
        "EncryptionKey": "uriHp8yvGfcsPc8EGzsX8IeVTa04fc3x"
      },
    ]
  }
}
```

#### MonitorService1 appsettings.json
```json
{
  "Configuration": {
    "Endpoint": "tcp://192.168.1.100:3600",
    "EncryptionKey": "koP655x07rFssLM2Uj38piEWRbapa1X9"
  }
}
```

#### MonitorService2 appsettings.json
```json
{
  "Configuration": {
    "Endpoint": "tcp://192.168.1.200:3600",
    "EncryptionKey": "uriHp8yvGfcsPc8EGzsX8IeVTa04fc3x"
  }
}
```

Agents connected from MonitoringService1 would need to use it's encryption key, and Agents connected from MonitoringService2 would need to use it's encryption key they cannot cross over.