AquaCore has its own public API for all the developers out there. Here you have explanation on how to use the API and easily get AquaCore info into your plugin. Most of the methods in API are read-only.
# Usage guide
* [Adding AquaCore to your project](#adding-dependency)
* [Getting information about player data](#player-data-usage)
* [Getting information about rank data](#rank-data-usage)
* [Getting information about global player](#global-player-usage)
* [Getting information about punishments](#punishments-usage)

![Design](https://i.imgur.com/L0ADn4x.png)

# Adding Dependency
To add AquaCoreAPI dependency simply download the jar [here](https://www.mc-market.org/resources/) and than add it your IDEA project dependencies.
When the plugin is enabled, an instance of AquaCoreAPI can be obtained statically from the AquaCoreAPI class. (ex: AquaCoreAPI.INSTANCE)

# Player Data Usage
PlayerData object is related to online player and requires UUID to be accessed.
To get access to specific player's data use the following code.

`PlayerData playerData = AquaCoreAPI.INSTANCE.getPlayerData(UUID);`

From now on you have access to different methods from already created object "playerData".
`* getActiveGrants()
`
