## This page details each option in the configuration file.

### For help with Slot and Queue configuration, see [this page](https://github.com/nitricspace/MatsuQueue/wiki/Slots-and-Queues/)
<br>

### serverFullMessage
Message that will be sent to a player's chat if they connect to the proxy and are sent to the queue.
<br><b>Default:</b> `'&6Server is full'`

### connectingMessage
Message that will be sent to a player's chat as they are sent from the queue to the destination server.
<br><b>Default:</b> `'&6Connecting to the server...'`

### positionMessage
Message that will sent to each player's chat periodically to inform them of their position in the queue.
<br><b>Default:</b> `'&6Your position in queue is &l{pos}'`

### queueServerKey
The name of your queue server as it appears in your Bungeecord config.yml file.
<br><b>Default:</b> `queue`

### destinationServerKey
The name of your destination server as it appears in your Bungeecord config.yml file.
<br><b>Default:</b> `main`

### useLuckPerms
Whether or not your network uses LuckPerms as its permission plugin.
<br><b>Default:</b> `"false"`
<br><b>Warning: This fork is designed to work with LuckPerms. While it will likely work using any other permissions system, they are unsupported.</b>

### verbose
Whether or not to enable verbose logging to the console. This is used for debugging and if you are submitting an issue report, you may need to include logs with verbose enabled. For regular use, this can be left default.
<br><b>Default:</b> `"false"`

[Slots and Queues](https://github.com/nitricspace/MatsuQueue/wiki/Slots-and-Queues/)