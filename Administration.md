# Prepare INIDBI2
1. The INIDBI2 Mod uses ini files for data storage. These files are located in a folder called **db** in the mod structure. If this folder does not exist, create it. Otherwise the mod isn't able to create the ini-files.
2. Also use the latest version of INIDBI2. At the moment this is v2.06

# Create Admin
1. To create an admin for PPS you first must start Arma with CBA/PPS and Arma Server with CBA/PPS/INIDBI2. 
2. Next you must allow sending data to Server by Opening the addon options in Arma, going to the **PPS Client Einstellungen** and tick **Daten senden erlauben**, see screenshot.

![PPS Client Settings](https://github.com/y0014984/pps/blob/master/screenshots/pps-screenshot-08.png)

3. Then you have to start a multiplayer game on yout server and connect your client. At this point the client connects to server and the server adds an entry for that player in his db file, called pps-players.ini
4. Now you can locate the pps.players.ini file in mod folder of inidbi, for example @INIDGBI2\db\pps-players.ini
5. Open the file with an editor of your choice, locate the entry block for your player, like this one:

[76561197994306240]  
playerName=""y0014984""  
playerUid=""76561197994306240""  
isAdmin="false"  
isAdminLoggedIn="false"  

6. Now change the isAdmin entry to `isAdmin="true"`
7. The next time you oben the PPS interface you are able to login as admin with button on the left bottom and then to start an event, which allows the recording of statistics.
8. For every player the will be a statistics db file with name scheme pps-player-XXXXXXXXXXXXXXXXX.ini containing the statistics.
