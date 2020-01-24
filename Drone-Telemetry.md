## NuGet Package References

The most convenient way to reference the API is via the NuGet packages. Those relevant to monitoring and capturing drone telemerty are summarised in the table, below.

| Repo | NuGet Package | Purpose |
| --- | --- | --- |
| [TelloCommander](https://github.com/davewalker5/TelloCommander/) | [TelloCommander](https://www.nuget.org/packages/TelloCommander/) | Core Tello control API |
| [TelloCommanderDb](https://github.com/davewalker5/TelloCommanderDb/) | [TelloCommander.Data](https://www.nuget.org/packages/TelloCommander.Data/) | Core SQL telemetry capture API |
| [TelloCommanderDb](https://github.com/davewalker5/TelloCommanderDb/) | [TelloCommander.Data.InMemory](https://www.nuget.org/packages/TelloCommander.Data.InMemory/) | EF database context for an in-memory database |
| [TelloCommanderDb](https://github.com/davewalker5/TelloCommanderDb/) | [TelloCommander.Data.Sqlite](https://www.nuget.org/packages/TelloCommander.Data.Sqlite/) | EF database context for a SQLite database |

## Monitoring Drone Telemetry

The DroneStatusMonitor class reads the status from the drone, parses the raw status and presents those values to the calling application. It also provides an event subscription model for receiving updates to the drone status. Note that drone status will only be broadcast by the drone if it is in API mode.

To use it, first reference the required namespace:

```csharp
using TelloCommander.Status;
```

The following code snippet will create an instance of the monitor, begin monitoring drone status in the background and register the "OnDroneStatusUpdate" method as the callback to handle updates to the drone status:

```csharp
DroneStatusMonitor monitor = new DroneStatusMonitor();
monitor.Listen(DroneStatusMonitor.DefaultTelloStatusPort);
monitor.DroneStatusUpdated += OnDroneStatusUpdated;
```

The following illustrates a stub method for handling drone status update events:

```csharp
private static void OnDroneStatusUpdated(object sender, DroneStatusEventArgs e)
{
    if (string.IsNullOrEmpty(e.Status.Error) &&!string.IsNullOrEmpty(e.Status.Status))
    {
    }
}
```

Note that it's essential to check there has not been an error reading the status and that there is some data in the raw status value returned before attempting to access the parsed property values.

The DroneStatusEventArgs class has a "Status" member that is a concrete instance of the IDroneStatus interface. That interface requires implementation of the following fields:

| Member | Type | Contains |
| --- | --- | --- |
| Sequence | int | A sequence number that increments every time the status is retrieved |
| Status | string | The raw status value returned by the drone |
| Error | string | If an error occurred while reading the status, the error message |
| RawValues | Dictionary<string, string> | The raw status parsed into a dictionary of values as strings |
| Attitude | Attitude | The current pitch, roll and yaw of the drone |
| Speed | Speed | The speed of the drone in X, Y and Z |
| Temperature | Temperature | The temperature of the drone, Minimum and Maximum values |
| TOF | decimal | Current TOF |
| Height | decimal | Height in cm |
| Battery | decimal | Remaining battery charge, % |
| Barometer | decimal | Barometric pressure |
| Time | decimal | Motor "on" time |
| Acceleration | Acceleration | The current acceleration in X, Y, Z |

For example, the following could be used to output the current height to the console in the event handler for drone status updates:

```csharp
Console.WriteLine(e.Status.Height);
```

## Capturing Drone Telemetry to CSV

The DroneStatusMonitor supports writing status information to a CSV file at defined intervals:

```csharp
monitor.StartCapture("path_to_file", interval_in_milliseconds);
```

For example, the following will write status information to a file called "tello.csv" in the current working directory at 1 second intervals:

```csharp
monitor.StartCapture("tello.csv", 1000);
```

To stop capture:

```csharp
monitor.StopCapture();
```

If the file does not exist, it is created and column headers are written to it before starting to write status records. If it already exists, it's appended to and the column headers are not written to it.

The columns output to the file are as follows:

| Column Order | Name | Contains |
| --- | --- | --- |
| 1 | Date | Date and timestamp for the record |
| 2 | Sequence | Sequence number (see [Monitoring Drone Status](Monitoring-Drone-Status), above) |
| 3 | Pitch | The pitch of the drone |
| 4 | Roll | The roll of the drone |
| 5 | Yaw | The yaw of the drone |
| 6 | Speed X | The speed of the drone along the X axis |
| 7 | Speed Y | The speed of the drone along the Y axis |
| 8 | Speed Z | The speed of the drone along the Z axis |
| 9 | Temperature Minimum | Drone temperature minimum |
| 10 | Temperature Maximum | Drone temperature maximum |
| 11 | TOF | TOF sensor distance tothe ground |
| 12 | Height | Drone height in dm |
| 13 | Battery | Battery charge as a percentage |
| 14 | Barometer | Barometric pressure |
| 15 | Time | Time of flight |
| 16 | Acceleration X | The acceleration of the drone along the X axis |
| 17 | Acceleration Y | The acceleration of the drone along the Y axis |
| 18 | Acceleration Z | The acceleration of the drone along the Z axis |
| 19 | Error | Any errors generated reading the status or an empty string if none |

## Capturing Drone Telemetry to a SQL Database

This section is under construction