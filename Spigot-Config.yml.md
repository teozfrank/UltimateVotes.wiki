As of 17/03/2020 this is the contents of the config.yml


ultimatevotes:
    configversion: 2.7 **- this is the config version, it is not to be edited by the user as it is used for auto updating outdated config files**

    checkforupdates: true **- should the plugin check for newer versions of the plugin?**
# mysql settings
    mysql:
        enabled: false
        host: 'localhost'
        port: '3306'
        database: 'ultimatevotes'
        user: 'root'
        pass: ''
        maintainconnection: true
# reward settings
    rewards:
        enabled: true
        rewardsbyworld: false
        cumulativerewards:
#if set to true, the vote count from the monthly votes will be used for cumulative rewards, if set to false, it will use the count of the alltime vote count.
            rewardbymonthlyvotescount: true
        claiming:
            useclaimcommand: false
            rewardonline: false
            useclaimgui: false
# top voters log settings, at the end of the month the top 5 voters are recorded into the database
    topvoterslog:
        enabled: true
        limit: 5
# vote settings
    votes:
        autoresetmonthlyvotes: false
        usingbungeecord: false
# set loadonstartup to true when you have enabled mysql
        loadonstartup: false
        autoreloadvotesinterval: 12000
        broadcast:
# does the voting player have to be online for the broadcast to take effect?
            online: true
# are the vote broadcasts enabled?
            enabled: true
        votereminder:
            enabled: true
            interval: 15000
            disabledworlds:
              - 'exampledisabledworld'
        joinmessage:
            enabled: true
# debug settings
    debug:
        enabled: false