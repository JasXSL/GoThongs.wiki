If you followed the [spawn monster](Tut | Spawn Monster) tutorial, we have a worm tied to the SpawnKit B. Here I'm going to show how to spawn those with a trigger.

A trigger is a bit of code that is set off by a monster colliding with an object or through a sensor or any other user generated input other than interactions. The devkit comes with a trigger template that you can use and will be set off once a player collides with it, then delete itself.

Let's see how to use the preset trigger.

First off I say spawn Trigger, if the level can't find the local asset Trigger, make sure you drop it in from the level scripts package included with your level. I'll put the trigger between two boxes just so I can remember where it is, as the trigger will be invisible.

IMG1

The template trigger wants a JSON array in the description consisting of [(str)scale, (int)flags, (str)name]. The spawner will save any data from a portal object as long as the description starts with $. You can just leave the flags at 1. I'll set the description to the following:

`$["<1.84377, 0.08072, 2.45967>",1,"SPAWN_B"]`

IMG2

Next up I'm going to say "add" and wait a few seconds, the trigger should have been added as a custom asset. If it was added as a HUD asset, then you either messed up the name of the prim (should be exactly: Trigger). Or you forgot to drop the trigger into the level inventory. In either case you will need to make sure the trigger object is inside the level inventory and then say listSpawns, use remSpawn x where x is the index of the trigger that got incorrectly added, and then use "add" again. After it's saved, say close and despawn any active items.

IMG3

Now we need to add 