This is how to setup UltimateVotes on a standalone server.

You will need the following plugins to use UltimateVotes on a standalone server:

    -> UltimateVotes
    -> WorldEdit (Optional if you want to use the wall of signs feature)
    -> Votifier / NuVotifier

  1. Copy all three plugins into your plugins folder.
  2. Restart your spigot server. It will now create the default configs for the plugin.
  3. Edit **config.yml** for ultimatevotes and enter your mysql database settings .**Please note:** The database needs to exist as the plugin will not create it.
  4. Restart your server and all going well the plugin will connect to the mysql database and create the tables required for it.

To test voting you can use this website to test is the plugin working: https://mctools.org/votifier-tester

Enter your ip of your server, the port and public key from your Votifier settings. 

The next step is to setup your rewards, please check out the rewards setup guide to get started.

**Common problems:**
* YML config parsing error. If you are new to editing YML files please pass your modifications through this YML parser and ensure no errors otherwise their will be problems on the plugin when it tries to load a config file with parsing errors. https://yaml-online-parser.appspot.com/
* Incorrect MySQL details - Please check and verify that your mysql details are correct and to enclose them in single quotes (') not (").
* Incorrect permissions - Please make sure you have the correct permissions to use the plugin.
* Missing dependencies - Please make sure you have all the required dependencies installed for the plugin.
* Closed votifier port - Please make sure the port you are using for votifier is open and allows connections to your server externally. (8192 default) https://www.yougetsignal.com/tools/open-ports/

**Please make sure you have checked the above common problems before reporting them.**
