## Monitoring Drone Telemetry

Note that it is necessary to connect to the drone using the API before attempting to monitor drone telemetry.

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

## Writing Drone Telemetry to the Console

The DroneStatusMonitor class reads the status from the drone, parses the raw status and presents those values to the calling application. It also provides an event subscription model for receiving updates to the drone status.

To use it, first reference the required namespaces:

```csharp
using TelloCommander.Status;
```

The following code snippet can be cut and pasted into a console application's "Program" class to demonstrate the status monitor:

```csharp
static void Main(string[] args)
{
    // Note that the drone must already be in API mode for the monitoring
    // to work. Create an instance of the monitor and start listening in
    // the background. Subscribe to status update events to report status
    DroneStatusMonitor monitor = new DroneStatusMonitor();
    monitor.Listen(DroneStatusMonitor.DefaultTelloStatusPort);
    monitor.DroneStatusUpdated += OnDroneStatusUpdated;

    // Optionally, capture the status to a CSV file
    // monitor.StartCapture("path_to_csv", interval_in_milliseconds);

    while (true)
    {
        Thread.Sleep(1000);
    }
}

private static void OnDroneStatusUpdated(object sender, DroneStatusEventArgs e)
{
    Console.WriteLine($"{DateTime.Now.ToString("hh:mm:ss.fff")} Status : {e.Status.Status}");
    if (!string.IsNullOrEmpty(e.Status.Error))
    {
        Console.WriteLine($"{DateTime.Now.ToString("hh:mm:ss.fff")} Error  : {e.Status.Error}");
    }
    else if (!string.IsNullOrEmpty(e.Status.Status))
    {
        // If there's no error and the status has a value, it's been successfully read and
        // the public properties on the monitor will be populated. The sequence number is
        // incremented every time the status is read from the drone. If it stops increasing
        // for any length of time, then either the monitor has stopped or the drone has
        // stopped  broadcasting its status
        Console.WriteLine($"{DateTime.Now.ToString("hh:mm:ss.fff")} Sequence     : {e.Status.Sequence}");
        Console.WriteLine($"{DateTime.Now.ToString("hh:mm:ss.fff")} Attitude     : {e.Status.Attitude.ToString()}");
        Console.WriteLine($"{DateTime.Now.ToString("hh:mm:ss.fff")} Speed        : {e.Status.Speed.ToString()}");
        Console.WriteLine($"{DateTime.Now.ToString("hh:mm:ss.fff")} Temperature  : {e.Status.Temperature.ToString()}");
        Console.WriteLine($"{DateTime.Now.ToString("hh:mm:ss.fff")} TOF          : {e.Status.TOF}");
        Console.WriteLine($"{DateTime.Now.ToString("hh:mm:ss.fff")} Height       : {e.Status.Height}");
        Console.WriteLine($"{DateTime.Now.ToString("hh:mm:ss.fff")} Battery      : {e.Status.Battery}");
        Console.WriteLine($"{DateTime.Now.ToString("hh:mm:ss.fff")} Barometer    : {e.Status.Battery}");
        Console.WriteLine($"{DateTime.Now.ToString("hh:mm:ss.fff")} Time         : {e.Status.Time}");
        Console.WriteLine($"{DateTime.Now.ToString("hh:mm:ss.fff")} Acceleration : {e.Status.Acceleration.ToString()}");
    }
}
```

The status is reported as follows:

```
09:54:23.639 Status : pitch:0;roll:0;yaw:0;vgx:0;vgy:0;vgz:0;templ:0;temph:0;tof:0;h:0;bat:0;baro:0.00;time:0;agx:0.00;agy:0.00;agz:0.00;
09:54:23.639 Sequence     : 5
09:54:23.639 Attitude     : Pitch: 0 Roll: 0 Yaw: 0
09:54:23.640 Speed        : X: 0 Y: 0 Z: 0
09:54:23.640 Temperature  : Minimum: 0 Maximum: 0
09:54:23.640 TOF          : 0
09:54:23.640 Height       : 0
09:54:23.640 Battery      : 0
09:54:23.640 Barometer    : 0
09:54:23.640 Time         : 0
09:54:23.640 Acceleration : X: 0.00 Y: 0.00 Z: 0.00
```

Please note that the drone must be in API mode in order for drone status to be reported. This can be achieved by creating a DroneCommander and connecting to the drone (see above).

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
| 2 | Sequence | Sequence number (see [Monitoring Drone Telemetry](#Monitoring-Drone-Telemetry), above) |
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

THIS SECTION IS UNDER CONSTRUCTIONS