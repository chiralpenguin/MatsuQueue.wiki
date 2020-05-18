## This page details queue commands and their permission nodes.

### For help with Slot and Queue permission nodes, see [this page](https://github.com/nitricspace/MatsuQueue/wiki/Slots-and-Queues/)
<br>
### /queuejoin
This command allows players to manually join the queue if they have left. It is handled the same was as if they are joining the proxy.
<br>Permission: `queue.joinqueue`

### /queueleave
This command allows players to manually leave the queue and remain the queue server, or whatever server they have changed to. It is handled the same was as if they have left the proxy without being connected to the destination server.
<br>Permission: `queue.leavequeue`

### /updateslots (Unsupported)
This command refreshes the plugin's capacity values for each slot type using the values in the config. This allows you to change the capacity of your slots while the server is running for load management or performance reasons. If the capacity decreases, players will not be able to join until enough players have left to reach the new capacity. If the capacity increases, players will be sent from the queue to fill the slots until the new capacity has been reached.
<br><i>Only available to run from console.</i>`

### /queuedebug
This command outputs debugging information for use in reporting issues.
<br><i>Only available to run from console.</i>`