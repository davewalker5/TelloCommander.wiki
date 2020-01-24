## Components of the API

The API is distributed as a set of repos and associated NuGet packages, as follows:

| Repo | NuGet Package | Purpose |
| --- | --- | --- |
| [TelloCommander](https://github.com/davewalker5/TelloCommander/) | [TelloCommander](https://www.nuget.org/packages/TelloCommander/) | Core Tello control API |
| [TelloCommanderDb](https://github.com/davewalker5/TelloCommanderDb/) | [TelloCommander.Data](https://www.nuget.org/packages/TelloCommander.Data/) | Core SQL telemetry capture API |
| [TelloCommanderDb](https://github.com/davewalker5/TelloCommanderDb/) | [TelloCommander.Data.InMemory](https://www.nuget.org/packages/TelloCommander.Data.InMemory/) | EF database context for an in-memory database |
| [TelloCommanderDb](https://github.com/davewalker5/TelloCommanderDb/) | [TelloCommander.Data.Sqlite](https://www.nuget.org/packages/TelloCommander.Data.Sqlite/) | EF database context for a SQLite database |
| [TelloCommanderConsole](https://github.com/davewalker5/TelloCommanderConsole) | [TelloCommander.CommandLine](https://www.nuget.org/packages/TelloCommander.CommandLine/) | Basis for a command-line controller for the Tello with example application |

## TelloCommander Project Structure

| Project Name | Type | Targets | Comments |
| --- | --- | --- | --- |
| TelloCommander | Class library | .NET Standard 2.1 | API |
| TelloCommander.Tests | MS Test | .NET  Core 3.0 | Unit Tests |
| TelloSimulator | Console | .NET Core 3.0 | Simulator that can be used with the demonstration application to simulate control of the drone |

## TelloCommanderDb Project Structure

| Project Name | Type | Targets | Comments |
| --- | --- | --- | --- |

##  TelloCommanderConsole Project Structure

| Project Name | Type | Targets | Comments |
| --- | --- | --- | --- |
