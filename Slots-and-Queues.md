This page will explain the basics of MatsuQueue's slot and queue system, using the default file as an example.

## Slots
```yaml
  standard:
    capacity: 100
    permission: default
  reserved:
    capacity: 20
    permission: reserved
```

In this example, the destination server has two slot types, standard and reserved. The standard slot type has a capacity of 100 players and has the "default" permission. This means, this slot type will be used when players do not have a permission node. You **must** have 1 slot type with "default" as the permission node.

The reserved slot type has 20 slots and the "reserved" permission. Players with the reserved slot permission will only use the reserved slots. This means they can join when the standard slot type has 100 players and will only be sent to the queue if the reserved slots are already full.

## Queues
```yaml
  standard:
    priority: 2
    slots: standard
    permission: default
    tabHeader: '\n&dMatsuQueue\n\n&6Server is full\n&6Position in queue: &l{pos}\n'
    tabFooter: \n&6You can donate at (Donation Link) for priority queue, or for a
      reserved slot.\n
  priority:
    priority: 1
    slots: standard
    permission: priority
    tabHeader: '\n&dMatsuQueue\n\n&6Server is full\n&6Position in queue: &l{pos}\n'
    tabFooter: \n&6Thank you for donating for priority queue!\n
  reserved:
    priority: 1
    slots: reserved
    permission: reserved
    tabHeader: '\n&dMatsuQueue\n\n&6Server is full\n&6Position in queue: &l{pos}\n'
    tabFooter: \n&6Thank yo ufor donating for a reserved slot!\n
```

In this example, the standard slot type has two queues; standard and standardpriority. 

The standard queue has a priority of 2, is associated with the "standard" slot type and uses the "default" permission node. This means, this queue will be used when players do not have a permission node. You **must** have 1 queue with "default" as the permission node. The "tabHeader" and "tabFooter" sections control what players in this queue will see on their playerlist when they are in the queue. The "{pos}" placeholder is their position in the queue.

The priority queue has a priority of 1, is associated with the "standard" slot type and uses the "priority" permission node. As it has a lower priority value, players in this queue have **higher** priority over players in the standard queue and will skip ahead of them. 

The priority queue has a priority of 1, is associated with the "reserved" slot type and uses the "reserved" permission node. As the queue is associated with the "reserved" slot type, players with the permission for this queue will use that slot type, rather than the default "standard" slot type.

<b>Make sure to update the "slots" and "queue" lists at the bottom of the configuration file with the names of the current queues and slots.</b>

## Understanding Queue Permissions
To assign a player/group to a queue type, you need to give it one permission which will determine the queue and the slot. If a great has no queue permission nodes, the plugin will assign it to whichever queue has the `matsuqueue.default.default` permission node.

![Permission Example](https://user-images.githubusercontent.com/50334616/79050729-e1126480-7c23-11ea-86b3-e50db0bdd411.png)

This shows how the plugin interprets permission nodes. The "default" slot permission, means the slot type the player will be assigned to is the "standard" slot type. The "priority" queue permission means the player will be sent to the "priority" queue for the "standard" slot type if the slot is full.

### Assigning Permissions
Currently, if a player has multiple queue permission nodes, they will be sent to the queue with the highest (lowest value) priority. This is perfect for most setups, where each permission group will inherit permissions from the previous group but should override it's queue permission.

For greater control, you can negate permission nodes so that only one is resolved per-group/player. In LuckPerms, this is achieved with `/lp group <groupname> permission set matsuqueue.standard.priority false` then `/lp group <groupname> permission set matsuqueue.reserved.reserved true`.

#### Note
This fork is intended for use in LuckPerms, other permissions plugins will work but are unsupported.