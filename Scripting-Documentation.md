# Plugin Access
The Roku Network Remote Plugin may be accessed via the Plugin ID of **com.duncanware.rokuNetworkRemote**

# Restarting the Plugin
```python
pluginId = "com.duncanware.rokuNetworkRemote"
rokuPlugin = indigo.server.getPlugin(pluginId)
rokuPlugin.restart()
```

# Scripting Actions

## Send Button Press
Send a remote button command to the Roku device. The `buttonSelect` property can be any of the following values:
- Navigation: `Up`, `Down`, `Left`, `Right`, `Select`, `Back`, `Home`
- Playback: `Play`, `Fwd`, `Rev`, `InstantReplay`
- Text Entry: `Enter`, `Backspace`
- Other: `A`, `B`, `Info`, `Search`, `FindRemote`, `Sleep`
- **Roku TV Only:** `PowerOn`, `PowerOff`, `Power`, `VolumeUp`, `VolumeDown`, `VolumeMute`, `ChannelUp`, `ChannelDown`, `InputTuner`, `InputAV1`, `InputHDMI1`, `InputHDMI2`, `InputHDMI3`, `InputHDMI4`

```python
rokuPlugin = indigo.server.getPlugin("com.duncanware.rokuNetworkRemote")
actionProps = {"buttonSelect": "Home", "repeatCount": "1"}
rokuPlugin.executeAction("remoteButtonToRoku", deviceId=123456789, props=actionProps)
```

## Send Keyboard String
Send text to the Roku as if typed on a keyboard. Useful for searches and text entry fields.

```python
rokuPlugin = indigo.server.getPlugin("com.duncanware.rokuNetworkRemote")
actionProps = {"rokuKeyboardText": "stranger things"}
rokuPlugin.executeAction("sendKeyboardString", deviceId=123456789, props=actionProps)
```

## Launch Channel/Application
Launch a specific channel or app on the Roku device. You'll need the app ID which can be found by querying the device or using the action dialog in the Indigo UI.

```python
rokuPlugin = indigo.server.getPlugin("com.duncanware.rokuNetworkRemote")
actionProps = {"rokuAppId": "12"}  # Example: Netflix
rokuPlugin.executeAction("launchChannel", deviceId=123456789, props=actionProps)
```

## Tune to Station (Roku TV)
For Roku TV devices with a built-in tuner, tune to a specific channel. Digital sub-channels are supported (e.g., "5.1").

```python
rokuPlugin = indigo.server.getPlugin("com.duncanware.rokuNetworkRemote")
actionProps = {"rokuTVChannel": "5.1"}
rokuPlugin.executeAction("tuneToStation", deviceId=123456789, props=actionProps)
```

## Download Channel Icons
Download icons for all installed channels to a specified directory (or the default Indigo static images folder).

```python
rokuPlugin = indigo.server.getPlugin("com.duncanware.rokuNetworkRemote")
actionProps = {"destinationOverride": ""}  # Empty string uses default directory
rokuPlugin.executeAction("downloadChannelIcons", deviceId=123456789, props=actionProps)
```

# Notes
- Replace `123456789` with your actual Roku device ID from Indigo
- All actions require the device to be enabled and communicating with the plugin