# Dublin Bus

This plugin allows users to look up real time info for Dublin Bus stops

## Commands

* **!dbus N** - Shows information for the next five buses due at the given stop
* **!stop** - An alias for !dbus

## Usage

### Stop

To show information for a particular stop, for example, stop number 497, use the following command:
```
!dbus 497
```
This will show the next five buses for this stop.

### Filter routes

Stop information can be filtered by providing the bus routes you want information for after the stop number. For instance, to show information for the 14 and 27b bus routes at stop 497, you can use the following command:
```
!dbus 497 14 27b
```
And you will be shown the next five buses due at the stop that match the routes you provided.

## Configuration

### channels

This option contains a list of channels that the plugin should respond to commands it defines.

### channelsToExclude

This is an array of strings that the command should ignore commands in. Only used if the channels option is set to 'all'

### channelsToJoin

This is an array of channels that the bot should join. The cards against humanity plugin doesn't support playing the games in multiple channels, so this should only contain one entry.
