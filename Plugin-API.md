# Wrapper.py Plugin API Reference #
***
__The API is divided into these sections:<br><br>__

| API Section | Description |
| ------ | ----------- |
| api.API | Basic plugin functionality, such as handling events, registering commands, and more. |
| api.Minecraft | Functions related to in-game features directly. |
| api.Player | Methods and data of a currently logged-in player. |
| api.Backups | Access to Wrapper's backup system (version 0.8.10 and later). |


***
###class api.API(wrapper, name='', id=None) ###
The API class contains methods for basic plugin functionality, such as handling events, registering commands, and more.
Most methods aren’t related to gameplay, aside from commands, but for core stuff. See the Minecraft class (accessible at self.api.minecraft) for more gameplay-related methods.
***
- blockForEvent(eventType)  
Blocks until the specified event is called.

- callEvent(event, payload)  
Invokes the specific event. Payload is extra information relating to the event. Errors may occur if you don’t specify the right payload information.

- getPluginContext(id)  
Returns the content of another plugin with the specified ID.
i.e. api.getPluginContext(“com.benbaptist.plugins.essentials”)

- getStorage(name, world=False)  
Return a storage object for storing configurations, player data, and any other data your plugin will need to remember across reboots.  
Setting world=True will store the data inside the current world folder, for world-specific data. Setting False will store the data in the wrapper-data folder.

- registerCommand(name, callback, permission=None)   
This registers a command that, when executed in Minecraft, will execute callback(player, args). permission is an optional attribute if you want your command to only be executable if the player has a specified permission node.  
'name' can be be a tuple of names; i.e. (“gm”, “gamemode”)   
'callback' – the name of your plugin method to be called.  
optional 'permission' is a string permission node (i.e., “essentials.fly”)  

- registerEvent(eventType, callback)   
Register an event and a callback. See [doc link needed here] for a list of events. callback(payload) when an event occurs, and the contents of payload varies between events.

- EventType – example; “player.dig”  
callback - the name of your plugin method to be called.

- registerPermission(permission=None, value=False)   
Used to set a default for a specific permission node.  
Note: You do not need to run this function unless you want certain permission nodes to be granted by default. i.e. essentials.list should be on by default, so players can run /list without having any permissions.

***

###class api.Minecraft(wrapper) ###
***

This class contains functions related to in-game features directly. These methods are located at self.api.minecraft.

***

- broadcast(message='', irc=False)   
Broadcasts the specified message to all clients connected. message can be a JSON chat object, or a string with formatting codes using the & as a prefix.  
Setting irc=True will also broadcast the specified message on IRC channels that Wrapper.py is connected to. Formatting might not work properly.

- console(string)  
Run a command in the Minecraft server’s console. The best way to do most things!

- getLevelInfo(worldName=False)  
Return an NBT object of the world’s level.dat.

- getPlayer(username='')  
Returns the player object of the specified logged-in player. Older wrappers Will raise an exception if the player is not logged in.  THIS NOW RETURNS "None" type if he player cannot be found.

- getPlayers()  
Returns a list of the currently connected players.

- getServer()  
Returns the server object.

- getSpawnPoint()  
Returns the spawn point of the current world.

- getTime() 
Returns the time of the world in ticks.

- getTimeofDay(format=0)  
Returns the server time of day. 0 = ticks, 1 = Military, else = civilian AM/PM, return -1 if no one is logged in or server is not started.

- getWorldName()  
Returns the world’s name.

- giveStatusEffect(player, effect, duration=30, amplifier=30)  
Gives the specified status effect to the specified target… Can also be done with console().

- isServerStarted()  
Returns a boolean if the server is fully booted or not.

- lookupUUID(uuid)  
Returns the username from the specified UUID. If the player has never logged in before and isn’t in the user cache, it will poll Mojang’s API. The function will raise an exception if the UUID is invalid.

- message(destination='', json_message={})  
DEPRECATED. Used to message some specific target. Use player.message() instead… may be removed in future releases.

- setBlock(x, y, z, tileName, dataValue=0, oldBlockHandling='replace', dataTag={})  
Sets a block at the specified coordinates with the specific details. Will fail if the chunk is not loaded… Can also be done with console().

- summonEntity(entity, x=0, y=0, z=0, dataTag={})  
Summons an entity at the specified coordinates with the specified data tag.

- teleportAllEntities(entity, x, y, z)  
Teleports all of the specific entity type to the specified coordinates… Can also be done with console().


from api.world - build 121: (not tested, may be api.minecraft.world)
```
def getEntityByEID(self, eid)
    """part of original wrapper."""
def countActiveEntities(self):
    """ return a count of all entities. """
def getEntityInfo(self, eid):
    """ get dictionary of info on the specified EID.  Returns None if fails """
def countEntitiesInPlayer(self, playername):
    """returns a list of entity info dictionaries for the specified players client. """
def existsEntityByEID(self, eid):
    """ A way to test whether the specified eid is valid """
def killEntityByEID(self, eid, dropitems=False, finishstateof_domobloot=True, count=1):
    """ takes the entity by eid and kills the first entity of that type around those coordinates """
```

***

###class api.Player(username, wrapper) ###

***

Player objects contains methods and data of a currently logged-in player. This object is destroyed when player logs off.

***

- actionMessage(message='')  
Not tested for 1.9 strict json. servers/clients after 1.7.4 should use player.message (which uses a /tellraw back-end).

- connect(ip, port)  
Upon calling, the player object will become defunct and the client will be transferred to another server (provided it has offline-mode turned on).  Ip will normally be localhost/127.0.0.1 and not accessible to anyone outside your network firewall.

- getDimension()  
Returns the player’s current dimension.  
-1 for Nether, 0 for Overworld, and 1 for End.

- getFirstLogin()  
Returns a tuple containing the timestamp of when the user first logged in for the first time, and the timezone (same as time.tzname).

- getGamemode()  
Returns the player’s current gamemode.

- getGroups()  
Returns a list of permission groups that the player is in.

- getHeldItem()  
Returns the item object of an item currently being held.

- getItemInSlot(slot)  


- getPosition()  
Returns a tuple of the player’s current position.

- hasGroup(group)  
Returns a boolean of whether or not the player is in the specified permission group.

- hasPermission(node)  
If the player has the specified permission node (either directly, or inherited from a group that the player is in), it will return the value (usually True) of the node. Otherwise, it returns False.

- isOp()  
Returns whether or not the player is currently a server operator.
message(message='') 

- openWindow(type, title, slots)  

- processColorCodes(message)  
Used internally to process old-style color-codes with the & symbol. Takes the text returns modified text containing the section sign (§) and the formatting code in lieu of the “&”

- setBlock(position)  
… Can also be done with console().

- setGamemode(gm=0)  
Sets the user’s gamemode… Can also be done with console().

- setPlayerFlying(fly)  
If fly is True, sets client to fly mode.

- setResourcePack(url)  
Sets the player’s resource pack to a different URL. If the user hasn’t already allowed resource packs, the user will be prompted to change to the specified resource pack. Probably broken right now.

- setVisualXP(progress, level, total)  


###class api.Backups(wrapper) ###
***

This class is a wrapping for the server backup system that is controlled by the wrapper properties "Backups" section. These methods are located at `self.api.backups`.

***
```
    def verifyTarInstalled(self):
        """
        checks for tar on users system.
        :return: True if installed, False if not (along with error logs and console messages).
        """

    def performBackup(self):
        """
        Perform an immediate backup
        :return: check console for messages (or wrapper backup Events)
        """

    def pruneBackups(self):
        """
        prune backups according to wrapper properties settings.
        :return: Output to console and logs
        """

    def disableBackups(self):
        """
        Allow plugin to temporarily shut off backups (only during this wrapper session).
        :return: None
        """

    def enableBackups(self):
        """
        Allow plugin to re-enable disabled backups or enable backups during this wrapper session.
        :return: True.  returns False if tar is not installed
        """

    def adjustBackupInterval(self, desired_interval):
        """
        Adjust the backup interval for automatic backups.
        :param desired_interval: interval in seconds for regular backups
        :return:
        """

    def adjustBackupsKept(self, desired_number):
        """
        Adjust the number of backups kept.
        :param desired_number: number of desired backups
        :return:
        """
```