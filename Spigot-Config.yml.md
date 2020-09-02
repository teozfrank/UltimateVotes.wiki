As of 02/09/2020 this is the contents of the config.yml

# General
    ultimatevotes:
        configversion: 2.8 -> the config version, users are not to modify this.
        checkforupdates: true -> should the plugin check for updates to the plugin?
        commands:
             swapvotewithvotesites: false -> should we swap vote with vote sites? If true when a user uses /vote it 
             will display vote sites instead of the normal command list.
# MySQL
    mysql:
        enabled: false -> This needs to be enabled for any database connections
        host: 'localhost' -> the host or url of the database
        port: '3306' -> the port of the database engine, the default for mysql is 3306
        database: 'ultimatevotes' -> the database name, NOTE: the plugin does not create this!
        user: 'root' -> the username of the database
        pass: '' -> the password of the database
        maintainconnection: true -> if set to true the plugin will create a single connection open for the database,
        if set to false the plugin will create and terminate a database connection for every SQL operation / query.

# Rewards
    rewards:
        enabled: true -> Enable / Disable giving rewards on a server
        rewardsbyworld: false -> Enable / Disable giving rewards based on the players world.
        cumulativerewards:
            rewardbymonthlyvotescount: true -> if set to true, the vote count from the monthly votes will be used for       
            cumulative rewards, if set to false, it will use the count of the alltime vote count.
        claiming:
            useclaimcommand: false -> Enable to allow rewards to be given by claiming them
            rewardonline: false -> Enable to reward players when they are online
            useclaimgui: false -> Enable to use claim GUI
# Top Voters Log
    topvoterslog:
        enabled: true -> Enable to log the top 5 voters to the database and the end of the month
        limit: 5 -> the amount of players to log to the database
# Vote Resets
    votes:
        autoresetmonthlyvotes: false -> Set to true to automatically reset votes at the end of the month
        usingbungeecord: false -> Set to true when using a bungeecord network
# Vote Cache
        autoreloadvotesinterval: 12000 -> How often, in ticks to reload the top voters cache (12000/20)/60) = 10 mins
# Broadcasts
        broadcast:
            online: true -> does the voting player have to be online for the broadcast to take effect?
            enabled: true -> set to true if vote broadcasts are enabled
        votereminder:
            enabled: true -> set to true if vote reminders are enabled
            interval: 15000 -> How often, in ticks to send a vote reminder (15000/20)/60) = 12.5 mins
            disabledworlds:
              - 'exampledisabledworld' -> A list of worlds where the vote reminder is disabled
        joinmessage:
            enabled: true -> Set to true to show the join message to every player
# Debug settings
    debug:
        enabled: false -> Set to true to enable debug mode. This is used for troubleshooting.