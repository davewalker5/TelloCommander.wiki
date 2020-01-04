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

Note that the commander will throw exceptions if it encounters an error condition so it is recommended to run commands within a try/catch block so that exceptions can be reported and the connection then closed down cleanly as necessary.

## Closing the Current Connection

To close the current connection:

```csharp
commander.Disconnect();
```

## Accessing Command History

The last response received by the commander instance can be accessed using the "LastResponse" property e.g.

```csharp
Console.WriteLine(commander.LastResponse);
```

The command/response and error history can be accessed using the  "History" property e.g.

```csharp
foreach (string entry  in commander.History)
{
    Console.WriteLine(entry);
}
```
