***
## Requirements
The following plugins must be installed on your server:
* [CommandHelper](http://build.sk89q.com/job/CommandHelper/lastSuccessfulBuild/artifact/target/commandhelper-3.3.1-SNAPSHOT.jar) 
* [TagAPI](http://dev.bukkit.org/media/files/675/329/TagAPI.jar)

## Installation
1. [Download the extension](http://build.zeoldcraft.com/job/CHTag/lastSuccessfulBuild/artifact/target/chtag-1.0.jar)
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
<th scope="row"> <a href="/wiki/CommandHelper/Staged/API/has_permission" title="CHTag/tag_refresh">tag_refresh</a>
</th>
<td> void
</td>
<td> <strong>[</strong>player, <strong>[</strong>player<strong>]</strong><strong>]</strong> <hr/> <strong>[</strong>player, <strong>[</strong>array<strong>]</strong><strong>]</strong>
</td>
<td> <a href="http://wiki.sk89q.com/wiki/CommandHelper/Exceptions#InvalidPluginException" title="CommandHelper/Exceptions">InsufficientPermissionException</a><br/>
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

## Credits
[LadyCailin](https://github.com/wraithguard01): writing CommandHelper

[mbaxter](https://github.com/mbax): writing TagAPI and being such a helpful/friendly member of the plugin community

[Zeoldcraft](http://zeoldcraft.com/): hosting [extensions](http://build.zeoldcraft.com/) and being an amazing server