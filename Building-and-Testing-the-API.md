# Building and Testing the API

## Prerequisites

You will need .NET Core 3.0 and the .NET CLI installed to build and run the API and test applications. Instructions for downloading and installing are on the .NET website:

[https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download)

This documentation demonstrates use of the .NET command line, rather than an IDE, for building, testing and running the API and test applications.

## Project Structure

| Project Name | Type | Targets | Comments |
| --- | --- | --- | --- |
| TelloCommander | Class library | .NET Standard 2.1 | API |
| TelloCommander.TestApp | Console | .NET Core 3.0 | Demonstration interactive console application for controlling the drone |
| TelloCommander.Tests | MS Test | .NET  Core 3.0 | Unit Tests |
| TelloSimulator | Console | .NET Core 3.0 | Simulator that can be used with the test application to simulate control of the drone |

## Building the Projects

To build the API and test applications, open a terminal window, change to the "src" folder of your working copy and run the following:

```
dotnet restore TelloCommander.sln
dotnet build TelloCommander.sln
```

## Running the Unit Tests

To run the unit tests, open a terminal window, change to the "src" folder of your working copy and run the following:

```
dotnet test TelloCommander.sln
```
