# Spigot Plugin Permissions:

## Player Commands and permissions:
Commands:

    /vote - Brings up this the vote command menu.
    /vote claim - Claim rewards.
    /vote top - View the top voters this month.
    /vote alltime - View the top voters of all time.
    /vote mtop - View your vote count for this month.
    /vote malltime - View your vote count for all time.
    /vote sites - View the voting website(s).
    /vote about - More about this plugin.

Permissions:

    ultimatevotes.player.* - Allows the use of all the following permission nodes.
    ultimatevotes.player.info - allows a player to read the info about the vote command.
    ultimatevotes.player.claim - allows a player claim rewards.
    ultimatevotes.player.top - allows a player to view the top monthly voters.
    ultimatevotes.player.alltime - allows a player to view the top all time voters.
    ultimatevotes.player.mytop - allows a player to view their monthly voters.
    ultimatevotes.player.myalltime - allows a player to view their all time votes.
    ultimatevotes.player.sites - allows a player to view the voting sites.

# Bungee Plugin Permissions:
Commands:

    /uvb - brings up command menu
    /uvb addtestvote <player> - add to add a test vote for a player
    /uvb reward <player> - Attempt to reward an online player using bungeecord communication.
    (they need to have unclaimed votes)
    /uvb convert <playername> - get the UUID of a player
    /uvb addtestvote <playername> - add a test vote for a player
    /uvb broadcast <message> - broadcasts a message to all connected bungeecord servers

Permissions:

    ultimatevotesbungee.admin - Only give to trusted players!

