AquaCore has its own public API for all the developers out there. Here you have explanation on how to use the API and easily get AquaCore info into your plugin. Most of the methods in API are read-only.
# Usage guide
* [Adding AquaCore to your project](#adding-dependency)
* [Getting information about player data](#playerdata-usage)
* [Getting information about rank data](#rank-data-usage)
* [Getting information about global player](#globalplayer-usage)
* [Getting information about punishments](#punishments-usage)

![Design](https://i.imgur.com/L0ADn4x.png)

# Adding Dependency
To add AquaCoreAPI dependency simply download the jar [here](https://www.mc-market.org/resources/) and than add it your IDEA project dependencies.
When the plugin is enabled, an instance of AquaCoreAPI can be obtained statically from the AquaCoreAPI class. (ex: `AquaCoreAPI.INSTANCE`)

# PlayerData Usage
PlayerData object is related to online player and requires `UUID` to be accessed.
To get access to specific player's data use the following code.

`PlayerData playerData = AquaCoreAPI.INSTANCE.getPlayerData(UUID);`

Now you have access to different methods showed bellow.
```java
    public boolean hasPermission(String permission)
    public boolean hasDefaultGrant() 
    public void loadAttachments(Player player)
    public List<Grant> getActiveGrants()
    public boolean hasRank(RankData rankData) 
    public RankData getHighestRank() 
    public String getLastSeenAgo() 
    public ChatColor getNameColor() 
    public Tag getTag()
    public int getCoins() 
    public void setCoins(int amount)
    public void addCoins(int amount)
    public void removeCoins(int amount)
    public String getTagColor() 
    public ChatColor getChatColor() 
    public boolean isNameTag()
    public void setNameTag(boolean value) 
    public boolean isVanished() 
    public boolean isInStaffMode()
```
# Rank Data Usage
`RankData` is a cached object which can be get from an instance of `AquaCoreAPI` class.

Getting any server's rank info
`RankData rankData = AquaCoreAPI.INSTANCE.getRankByName(String);`

Getting player's highest rank
`RankData rankData = AquaCoreAPI.INSTANCE.getPlayerRank(UUID);`

Now you have access to different methods showed bellow.
```java
    public ChatColor getColor() 
    public String getPrefix() 
    public String getSuffix()
    public String getName() 
    public boolean hasPermission(String value) 
    public boolean hasInheritance(String value)
    public String getDisplayName() 
    public ChatColor getChatColor()
    public boolean isGlobal()
    public boolean isBungee()
    public boolean isDefaultRank()
    public boolean isPurchasable()
    public List<String> getServers() 
    public List<String> getBungeePermissions() 
    private List<String> getAllPermissions()
    private List<String> getAvailablePermissions()
```
# GlobalPlayer Usage
AquaCore provides player's data which can be accessed from any server if player is connected to any synced server via Redis. This data is stored into `GlobalPlayer` object.

To get someone's global data use one of the next methods:

This method requires UUID or String(player's name) as argument.

`GlobalPlayer globalPlayer = AquaCoreAPI.INSTANCE.getGlobalPlayer(UUID|String);`

Now you have access to different methods showed bellow.
```java
    public String getName()
    public String getAddress()
    public List<String> getPermissions()
    public int getRankWeight()
    public int getPunishPriority() 
    public int getVanishPriority()
    public boolean isStaffChatAlerts() 
    public boolean isOp() 
    public boolean hasPermission(String value) 
    public boolean isAdminChatAlerts()
    public boolean isHelpopAlerts()
    public boolean isReportAlerts() 
    public boolean isNameMCVerified()
    public String getRankName()
    public String getLastServer() 
    public String getDisplayName()
    public void sendMessage(String message) 
    public void playSound(String sound) 
```
