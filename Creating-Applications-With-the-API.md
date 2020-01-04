## Main Classes and Interfaces

The main code modules of interest are: 

| Name | Namespace | Purpose |
| --- | --- | --- |
| ConnectionType | TelloCommander.CommandDictionaries | Enumeration for connection types |
| CommandDictionary | TelloCommander.CommandDictionaries | Read and contain the active command dictionary |
| ITelloConnection | TelloCommander.Interfaces | Interface describing the capabilities of a Tello connection |
| TelloConnection  | TelloCommander.Connections | Concrete implementation of ITelloConnection for connecting to a drone or the simulator |
| DroneCommander | TelloCommander.Commander | The main API for applications using TelloCommander |


*** TO BE COMPLETED ***