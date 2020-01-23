## Referencing the API

The most convenient way to reference the API is via the NuGet packages. Release 1.0.0.5 of TelloCommander introduces the ability to stream drone telemetry to a SQL database for subsequent analysis and splits the project into the following repos/libraries/NuGet packages:

| Repo | NuGet Package | Purpose |
| --- | --- | --- |
| [TelloCommander](https://github.com/davewalker5/TelloCommander/) | [TelloCommander](https://www.nuget.org/packages/TelloCommander/) | Core Tello control API |
| [TelloCommanderDb](https://github.com/davewalker5/TelloCommanderDb/) | [TelloCommander.Data](https://www.nuget.org/packages/TelloCommander.Data/) | Core SQL telemetry capture API |
| [TelloCommanderDb](https://github.com/davewalker5/TelloCommanderDb/) | [TelloCommander.Data.InMemory](https://www.nuget.org/packages/TelloCommander.Data.InMemory/) | EF database context for an in-memory database |
| [TelloCommanderDb](https://github.com/davewalker5/TelloCommanderDb/) | [TelloCommander.Data.Sqlite](https://www.nuget.org/packages/TelloCommander.Data.Sqlite/) | EF database context for a SQLite database |
| [TelloCommanderConsole](https://github.com/davewalker5/TelloCommanderConsole) | [TelloCommander.CommandLine](https://www.nuget.org/packages/TelloCommander.CommandLine/) | Basis for a command-line controller for the Tello with example application |

## Main Classes and Interfaces

The main code modules of interest are: 

| Name | Namespace | Purpose |
| --- | --- | --- |
| ConnectionType | TelloCommander.CommandDictionaries | Enumeration for connection types |
| CommandDictionary | TelloCommander.CommandDictionaries | Read and contain the active command dictionary |
| ITelloConnection | TelloCommander.Interfaces | Interface describing the capabilities of a Tello connection |
| TelloConnection  | TelloCommander.Connections | Concrete implementation of ITelloConnection for connecting to a drone or the simulator |
| DroneCommander | TelloCommander.Commander | The main API for applications using TelloCommander |
| ResponseParser | TelloCommander.Response | Process drone "read" command responses to usable numeric values |
| DroneStatusMonitor | TelloCommander.Status | Background monitoring of the status of the drone |

## Creating a Connection to the Drone

To connect to a Tello drone at the published address and on the published port:

```csharp
using TelloCommander.CommandDictionaries;
using TelloCommander.Commander;
using TelloCommander.Connections;

var dictionary = CommandDictionary.ReadStandardDictionary(version);
var commander = new DroneCommander(new TelloConnection(), dictionary);
commander.Connect();
```

"version" is a string containing the API version number e.g. "1.3.0.0".

## Creating a Connection to the Simulator

To connect to a local copy of the simulator:

```csharp
using TelloCommander.CommandDictionaries;
using TelloCommander.Commander;
using TelloCommander.Connections;

var dictionary = CommandDictionary.ReadStandardDictionary(version);
ITelloConnection connection = new TelloConnection(
                                    IPAddress.Loopback.ToString(),
                                    TelloConnection.DefaultTelloPort,
                                    ConnectionType.Simulator);
                            
var commander = new DroneCommander(connection, dictionary);
commander.Connect();
```

"version" is a string containing the API version number e.g. "1.3.0.0".

## Issuing Commands

To issue a command via a commander instance connected to a drone or the simulator:

```csharp
try
{
    commander.RunCommand(command);
}
catch (Exception ex)
{
}
```

Where "command" is a string containing the command and it's arguments e.g. "up 50".

Note that the commander will throw exceptions if it encounters an error condition so it is recommended to run commands within a try/catch block so that exceptions can be reported and the drone landed and connection closed down cleanly, if necessary.

## Closing the Current Connection

To close the current connection:

```csharp
commander.Disconnect();
```

Please make sure to land the drone before closing the connection.

## Accessing Command History

The last response received by the commander instance can be accessed using the "LastResponse" property e.g.

```csharp
Console.WriteLine(commander.LastResponse);
```

The command/response and error history can be accessed using the  "History" property e.g.

```csharp
foreach (string entry in commander.History)
{
    Console.WriteLine(entry);
}
```

## Processing Read Command Responses

The Tello API provides a number of commands for reading the status of the drone. Many of the responses are returned as delimited strings or strings containing numbers with units. To make these values easier to use in applications built using TelloCommander, a ResponseParser class is provided in the TelloCommander.Response namespace. This exposes methods to convert the responses from the drone into usable values, as follows:

| Method | Example Command | Example Response | Method Returns |
| --- | --- | --- | --- |
| ParseToNumber | height? | 6dm | decimal |
| ParseToRange | temp? | 60-61C | A tuple : (decimal minimum, decimal maximum) |
| ParseToDictionary | attitude? | pitch:9;roll:-36;yaw:-51; | Dictionary<string, string> |
| ParseToAcceleration | acceleration? | agx:-65.00;agy:31.00;agz:-994.00; | An instance of the Acceleration class, wth X, Y and Z properties |
| ParseToAttitude | attitude? | pitch:9;roll:-36;yaw:-51; | An instance of the Attitude class, with Pitch, Roll and Yaw properties |
| ParseToTemperature | temp? | 60-61C | An instance of the Temperature class, with Minimum and Maximum properties |

For example, assuming a connected DroneCommander instance, commander, the following code snippet would retrieve the current attitude and write it to the console:

```csharp
commander.RunCommand("attitude?");
Attitude a = ResponseParser.ParseToAttitude(commander.LastResponse);
Console.WriteLine($"Attitude : Pitch {a.Pitch}, roll {a.Roll}, yaw {a.Yaw}");
```

## Monitoring Drone Status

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

## Capturing Drone Status to CSV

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

## Exceptions

The following custom exceptions may be thrown by the API when running a command:

| Type | Meaning |
| --- | --- |
| CommandNotValidForConnectionTypeException | A command has been issued that is not valid for the current connection type |
| InvalidArgumentCountException | Too many or too few arguments supplied with a command |
| InvalidArgumentException | A numeric value is not a valid number or is out of the valid range |
| InvalidCommandException | Command is not in the current dictionary |
| InvalidDictionaryXmlException | Requested dictionary does not conform to the schema specified in the command dictionary XSD |
| InvalidValueRangeException | The dictionary contains a value range in which the minimum and maximum are the wrong way round |
| OptionalArgumentPositionException | The dictionary contains an argument list where mandatory and optional arguments are intermingled |
| TooLowToMoveDownException | A "down" command has been issued with a value that is not valid for the current drone height |
| ValueOutOfRangeException | A value is out of the minimum to maximum range for a command argument |
