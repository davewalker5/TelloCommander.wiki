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