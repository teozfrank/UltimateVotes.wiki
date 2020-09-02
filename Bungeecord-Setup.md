This is the setup guide for UltimateVotes for a Bungeecord network.

# Setting up the Bungeecord plugin

**Prerequisites:**

Please ensure you have removed any existing installations of Votifier from your spigot servers, it is not required. If you wish to keep your existing key pair please only remove votifier jar file dont delete your Votifer folder as you will need it when transferring over to NuVotifer.

First download the latest version of UltimateVotes from here: https://www.spigotmc.org/resources/ultimatevotes-1-8-8-spigot-bungeecord-uuid.516/

Second, download the required dependencies:

1. Yamler: https://www.spigotmc.org/resources/yamler.315/
2. NuVotifier: https://www.spigotmc.org/resources/nuvotifier.13449/

**Installation:**

1.Place UltimateVotesBungee.jar, Yamler.jar and NuVotifer.jar into your **Bungeecord plugins** folder.

2.Start up your bungeecord instance. UltimateVotesBungee will create the default configuration file for the plugin. Next stop your bungeecord instance.

3.Open up the config.yml for the plugin and change MySQLEnabled to true and fill out your MySQL details according to your setup.**Please note:** The database needs to exist as the plugin will not create it.

Each of the other bungeecord settings are explained in the comments of the config if you so wish to change them.

4.Now start your bungeecord instance. The plugin will attempt to connect to your MySQL database and create the tables used for the plugin.

# Bungeecord setup complete. Now to setup the Spigot plugin.

### Please note: NuVotifer or Votifier is NOT required on the spigot servers. Please ignore nuvotifiers reccomendations to setup vote forwarding, this will cause problems!

1. Next copy UltimateVotes.jar to each connected spigot server to the bungeecord instance. **WorldEdit** is optional if you want to use the sign wall feature of the plugin. 
2. Restart your spigot server. It will now create the default configs for the plugin.
3. Edit config.yml and enter your mysql database settings. Change **mysql** to true, and **usingbungeecord** to true also.
4. Restart your server and all going well the plugin will connect to the mysql database.

To test voting you can use this website to test is the plugin working: https://mctools.org/votifier-tester

Enter your ip of your server, the port and public key from your NuVotifier settings. 

**NOTE:** if you are moving from a votifier setup to NuVotifier setup you can copy the contents of the votifier folder over to the NuVotifier and restart your bungeecord instance. This will setup NuVotifier to use the same ip, port, public and private key pairs you used in the past.

The next step is to setup your rewards, please check out the rewards setup guide to get started.

**Common problems:**

* YML config parsing error. If you are new to editing YML files please pass your modifications through this YML parser and ensure no errors otherwise their will be problems on the plugin when it tries to load a config file with parsing errors. https://yaml-online-parser.appspot.com/
* Incorrect MySQL details - Please check and verify that your mysql details are correct and to enclose them in single quotes (') not (").
* Incorrect permissions - Please make sure you have the correct permissions to use the plugin.
* Missing dependencies - Please make sure you have all the required dependencies installed for the plugin.
* Closed BungeeVote / votifier port - Please make sure the port you are using for votifier is open and allows connections to your server externally. (8192 default), this can be checked with this tool -> https://www.yougetsignal.com/tools/open-ports/ just enter the ip of your server and port.
* Incorrectly setup bungeecord / plugin. If you vote and you are using the claim command and you use /claim and it shows that you have 0 claims even though in the database it shows you have more than one or you dont get rewarded after voting, then you may have setup your bungeecord instance incorrectly or you have not enabled bungeecord support in the plugin (set usingbungeecord to true in config.yml of each connected server instance using ultimatevotes AND bungeecord is set to true in the spigot.yml configuration file in the main server folder). 

**Please make sure you have checked the above common problems before reporting them.**


