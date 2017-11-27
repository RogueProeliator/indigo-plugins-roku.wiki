# Plugin Access
The TiVo Network Remote Plugin may be accessed via the Plugin ID of **com.duncanware.rokuNetworkRemote**

# Restarting the Plugin
    pluginId = "com.duncanware.rokuNetworkRemote"
    rokuPlugin = indigo.server.getPlugin(pluginId)
    rokuPlugin.restart()

# Scripting Actions
## Send Button Press
    rokuPlugin = indigo.server.getPlugin("com.duncanware.rokuNetworkRemote")
    actionProps = {"buttonSelect":"Home"}
    rokuPlugin.executeAction("remoteButtonToRoku", deviceId=123456789, props=actionProps)
## Send Keyboard String
    rokuPlugin = indigo.server.getPlugin("com.duncanware.rokuNetworkRemote")
    actionProps = {"rokuKeyboardText":"stranger"}
    rokuPlugin.executeAction("sendKeyboardString", deviceId=123456789, props=actionProps)