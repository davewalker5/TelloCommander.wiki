## Referencing the API

The most convenient way to reference the API is via the NuGet package:

[Tello Commander on Nuget.org](https://www.nuget.org/packages/TelloCommander/)

## Main Classes and Interfaces

The main code modules of interest are: 

| Name | Namespace | Purpose |
| --- | --- | --- |
| ConnectionType | TelloCommander.CommandDictionaries | Enumeration for connection types |
| CommandDictionary | TelloCommander.CommandDictionaries | Read and contain the active command dictionary |
| ITelloConnection | TelloCommander.Interfaces | Interface describing the capabilities of a Tello connection |
| TelloConnection  | TelloCommander.Connections | Concrete implementation of ITelloConnection for connecting to a drone or the simulator |
| DroneCommander | TelloCommander.Commander | The main API for applications using TelloCommander |

## Creating a Connection to the Drone

To connect to a Tello drone at the published address and on the published port:

```csharp
using TelloCommander.CommandDictionaries;
using TelloCommander.Commander;
using TelloCommander.Connections;
using TelloCommander.Interfaces;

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
