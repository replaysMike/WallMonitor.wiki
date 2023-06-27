As primarily a graphical display system, you can configure servers and devices to use different sprites of your choice. Built-in sprites are high resolution, suitable for large and small displays and each sprite is animated with random details for an extra busy look and feel.

This will be subject to additions in the future so you can fully get your geek on.

Each [service host](https://github.com/replaysMike/SystemMonitor/wiki/Service-Configuration) configuration can specify which sprites it would like to use using the following settings:

```json
{
  "DisplayName": "Server1",
  "ImageTheme": 1,
  "ImageSize": 1
}
```

There are two configurable values: `ImageTheme` and `ImageSize`. There are currently 4 image themes and 3 image sizes to choose from in each theme. There is also a special Data mode when the ImageTheme and ImageSize are set to 0.

# Data Mode
If you wish to display a value instead of a server image, you can set the **ImageTheme = 0** and **ImageSize = 0**. This will replace the server image with a numeric value and display the value of the first service in the list.

![image](https://github.com/replaysMike/SystemMonitor/assets/2531058/c55cac8e-c488-4d4d-8c6c-a7b5bc49f3c7)

## Data Mode Example

The following will display the total users from a Sql Server database using the `SqlServer` monitor.

```json
{
  "DisplayName": "Total Users",
  "ImageTheme": 0,
  "ImageSize": 0,
  "Monitors": [
    {
      "DisplayName": "Users",
      "Monitor": "SqlServer",
      "Enabled": true,
      "Configuration": {
        "ConnectionString": "Server=localhost;Database=MyDatabase;Trusted_Connection=True;TrustServerCertificate=True;Integrated Security=True;",
        "Query": "SELECT COUNT(*) FROM Users",
      }
    }
  ]
}
```

# Image Mode

Specifying an ImageTheme and ImageSize greater than 0 will display the appropriate sprite.

## ImageTheme 1
>ImageSize 1
>
>![ImageSize 1](https://github.com/replaysMike/SystemMonitor/assets/2531058/c760b822-8b98-4fbb-b71c-e5c6a26aa9f0)

>ImageSize 2
>
>![ImageSize 2](https://github.com/replaysMike/SystemMonitor/assets/2531058/238df2bd-840d-403b-a30f-65cbacc91ebb)

>ImageSize 3
>
>![ImageSize 3](https://github.com/replaysMike/SystemMonitor/assets/2531058/5a0e7648-8641-467b-b88c-485171589d56)

## ImageTheme 2

>ImageSize 1
>
>![ImageSize 1](https://github.com/replaysMike/SystemMonitor/assets/2531058/52f595f0-b2b8-4f7e-a255-1b6eb38fbf71)

>ImageSize 2
>
>![ImageSize 2](https://github.com/replaysMike/SystemMonitor/assets/2531058/895359cd-a731-4501-b1c1-e03a3088ae44)

>ImageSize 3
>
>![ImageSize 3](https://github.com/replaysMike/SystemMonitor/assets/2531058/919eb385-d1e7-489d-8a21-2b74811d17e7)

## ImageTheme 3

>ImageSize 1
>
>![ImageSize 1](https://github.com/replaysMike/SystemMonitor/assets/2531058/8cc4adc6-496b-4335-97e2-7d0d69796c10)

>ImageSize 2
>
>![ImageSize 2](https://github.com/replaysMike/SystemMonitor/assets/2531058/e99c4ccb-7bfd-41d9-a8e8-8dc5b65cdb18)

>ImageSize 3
>
>![ImageSize 3](https://github.com/replaysMike/SystemMonitor/assets/2531058/1a008ae3-5691-418d-804a-626a5b13557a)

## ImageTheme 4
>ImageSize 1
>
>![ImageSize 1](https://github.com/replaysMike/SystemMonitor/assets/2531058/d5049381-7d73-47da-83d5-e10a601998e2)

>ImageSize 2
>
>![ImageSize 2](https://github.com/replaysMike/SystemMonitor/assets/2531058/a70bdb33-c1fc-42ee-aed7-2806b16d37ca)

>ImageSize 3
>
>![ImageSize 3](https://github.com/replaysMike/SystemMonitor/assets/2531058/6b8a6ab0-01ef-4df7-af29-6c262d3da292)


