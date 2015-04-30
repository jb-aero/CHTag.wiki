***
## Requirements
The following plugins must be installed on your server:
* [CommandHelper](http://wiki.sk89q.com/wiki/CommandHelper) ([download](http://builds.enginehub.org/job/commandhelper/last-successful?branch=master))
* MC < 1.8: [TagAPI](http://dev.bukkit.org/server-mods/tag/) ([wget](http://dev.bukkit.org/media/files/799/358/TagAPI.jar))
* MC >= 1.8: [iTag](http://www.spigotmc.org/resources/itag.342/) ([wget](http://www.spigotmc.org/resources/itag.342/download?version=20142))

## Installation
1. [Download the extension](http://build.zeoldcraft.com/job/CHTag/)
2. Place the jar in plugins/CommandHelper/extensions

## API
### Function
<table width="100%" cellspacing="1" cellpadding="1" border="1" class="wikitable">
<tr>
<th scope="col" width="6%"> Function Name
</th>
<th scope="col" width="5%"> Returns
</th>
<th scope="col" width="10%"> Arguments
</th>
<th scope="col" width="10%"> Throws
</th>
<th scope="col" width="61%"> Description
</th>
<th scope="col" width="3%"> Since
</th>
<th scope="col" width="5%"> Restricted
</th></tr>
<tr id="tag_refresh">
<th scope="row"> <a href="/jb-aero/CHTag/wiki/tag_refresh" title="CHTag/tag_refresh">tag_refresh</a>
</th>
<td> void
</td>
<td> <strong>[</strong>player, <strong>[</strong>player<strong>]</strong><strong>]</strong> <hr/> <strong>[</strong>player, <strong>[</strong>array<strong>]</strong><strong>]</strong>
</td>
<td> <a href="http://wiki.sk89q.com/wiki/CommandHelper/Exceptions#InvalidPluginException" title="CommandHelper/Exceptions">InvalidPluginException</a><br/>
<p><a href="http://wiki.sk89q.com/wiki/CommandHelper/Exceptions#PlayerOfflineException" title="CommandHelper/Exceptions">PlayerOfflineException</a>
</p>
</td>
<td> Refreshes the given player's tag so that a player_tagged event fires. If no args are given, the current player is refreshed for all players. If the first arg is given, that player is refreshed for all players. The second arg can be a player or an array of players for whom the first player's tag should be refreshed for.
</td>
<td> 3.3.1
</td>
<td> <div style="background-color: green; font-weight: bold; text-align: center;">Yes</div>
</td></tr></table>
### Event
<table width="100%" cellspacing="1" cellpadding="1" border="1" class="wikitable">
<tr>
<th scope="col" width="7%"> Event Name
</th>
<th scope="col" width="36%"> Description
</th>
<th scope="col" width="18%"> Prefilters
</th>
<th scope="col" width="18%"> Event Data
</th>
<th scope="col" width="18%"> Mutable Fields
</th>
<th scope="col" width="3%"> Since
</th></tr>
<tr>
<th scope="row"> <b>player_tagged</b>
</th>
<td> This event is called when a player (and their name tag) comes into view of another, but only if you have TagAPI installed.
</td>
<td> <b>player</b>: <a href="http://wiki.sk89q.com/wiki/CommandHelper/Events/Prefilters#Macro" title="CommandHelper/Events/Prefilters">Macro</a><br/><b>tagged</b>: <a href="http://wiki.sk89q.com/wiki/CommandHelper/Events/Prefilters#Macro" title="CommandHelper/Events/Prefilters">Macro</a>
</td>
<td> <b>player</b>: The player who will see the name tag<br/><b>tagged</b>: The player who will have the tag over their head<br/><b>tag</b>: the tag that will be over the tagged player<br/><b>modified</b>: boolean of if the tag has already been changed
</td>
<td> <b>tag</b>: This accepts colors, but the total length must be no more than 16 characters. Changing the name will also change the skin of the tagged player to the skin of whoever you changed it to, due to skins being handled by the client.
</td>
<td> 3.3.1
</td></tr></table>

## Credits
[LadyCailin](https://github.com/LadyCailin): writing CommandHelper

[mbaxter](https://github.com/mbax): writing TagAPI and being such a helpful/friendly member of the plugin community

[Letsbuild](http://letsbuild.net/): hosting [extensions](https://letsbuild.net/jenkins/) and providing much of the feedback and feature requests that drive the CommandHelper community

[md_5](https://github.com/md-5): continuing Bukkit with Spigot and continuing TagAPI with iTag, and the hundreds of other things he's done to keep "bukkit" servers working.