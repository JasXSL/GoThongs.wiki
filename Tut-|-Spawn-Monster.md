I'll assume you have set up the level scripts as outlined [here](https://github.com/JasXSL/GoThongs/wiki/Dev%20%7C%20DevHUD) and a level already prepared.

Wear the DevHUD and the main HUD and say "spawn Worm" in chat where worm is the name of the monster you want to spawn. You can edit linked parts on the HUD and zoom out. All assets that can be spawned this way are in the red box.

![](http://jasx.org/lsl/got/media/github_wiki/00_moster_repo.jpg)

Position the worm any way you want and say "add". This will add to the list of monsters to spawn when the level starts. Wait 10 sec and you should see that the level added a HUD asset.

Because this is SL and we can't have nice things, we need to spawn things as the player goes along with the level. As such I will say "close" and hit Yes Close to despawn any currently rezzed assets (don't worry they are saved within the level). Then say "spawn Worm" again to spawn a second monster. This time I will say "add B" to add the new worm to a spawn kit called B. Wait 10 sec again and see that it gets added.

![](http://jasx.org/lsl/got/media/github_wiki/00_spawn.jpg)

Let's say I want to move the first worm. I say listSpawns to get a list of HUD spawned objects and their index. The one I want to move is on index 0, because it was the first one we added and you can tell that it's not in the B spawn-kit. Also if you are uncertain of which monster is which you can say testSpawn x where x is the index of the monster. Just make sure to close and running testSpawn again once you figure out the monster you want to edit. Otherwise if you save the same monsters multiple times they will spawn duplicates. Now say testSpawn 0 to spawn the monster in dummy-mode. If you want to test a monster live you just say testSpawn x 1. I move the dummy I spawned and then run "remSpawn 0" to remove the original spawn to the index. Then say "add", wait a few sec and see the monster gets added again, but this time as index 1 because we theoretically added a new monster.

![](http://jasx.org/lsl/got/media/github_wiki/00_move.jpg)

In the [Trigger](Tut | Trigger) tutorial I will show how to spawn the worm in spawn-kit "B".

Please note that you have a fairly finite level of monsters. Say "stats" in chat to see how much free memory you have.