## About Custom Commands

Custom commands are implemented in the API itself and while they may result in some "standard" drone commands being sent to the drone to achieve the desired effect the custom command itself is not sent to the drone.

## Custom Command Set

The following table lists the custom command set, including the versions of the API each command is supported in:

| Command | Arguments | Action | Supported In |
| --- | --- | --- | --- |
| runscript | filepath | Run the set of commands in the specified script | 1.0.0.0 |
| history | - | Write the command/response history to the console | 1.0.0.0 |
| writehistory | filepath | Write the command/response history to the specified file | 1.0.0.0 |
| wait | n | Pause for the specified delay, in seconds | 1.0.0.0 |
| forcefail | - | When working with a mock connection, force the next command to generate a failure response (for testing purposes) | 1.0.0.0 |
| responsedelay | n | For connections to the simulator, cause the simulator to delay its responses by the specified number of seconds (used to test timeout issues). A value of 0 for n removes the delay | 1.0.0.0 |
| receivetimeout | n | For connections to the simulator or drone, set the connection received timeout in seconds | 1.0.0.0 |
| sendtimeout | n | For connections to the simulator or drone, set the connection send timeout in seconds | 1.0.0.0 |

## Scripting

The script specified in the "runscript" command should be a text file containing a sequence of any of the commands supported by the command dictionary that's been loaded in the API.

For example, the following is a script that puts the drone through a simple set of movements, with a pause in the middle:

```
# Example Tello control script
battery?
takeoff
height?
up 50
height?
down 50
left 50
right 50
forward 50
back 50
runscript rotate.txt
land
battery?
```

### Comments

Comments are denoted by the "#" character and may be single line, as shown, or may be inline, in which case anything after the "#" character is treated as part of the comment:

```
takeof # Instruct the drone to take off
```

### Read Commands

Read commands in a script, such as the "height?" command, report their results in the command history and, in the [demonstration application](https://github.com/davewalker5/TelloCommanderConsole), to the console.

### Sub-Scripts

The script contains a "runcscript" command that runs the following "rotation" script:

```
# Rotate the drone by 180 degrees, wait, then rotate it back
cw 180
wait 5
ccw 180
```

Note that if the sub-script file is not an absolute path to the subscript, its path is assumed to be relative to the script that calls it. In this case, there is neither absolute nor relative path specified with the rotate.txt script so it is assumed to be in the same folder as its calling script.
