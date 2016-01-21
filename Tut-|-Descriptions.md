The GoThongs spawn system works on descriptions. You can configure things by spawning a dummy, using $ followed by data specific to the asset. Here we're going to take a look at how you can configure monster settings without needing to script anything.

I have spawned a Minor Skeleton dummy and set the description to `$[[0,72],[6,200]]`. Monsters take parameters in the form of a JSON array with sub array values of [(var)task,(var)val]. The first task (0) is monster runtime flags. This is a bitwise combination of Monster$RF_NOAGGRO (8) and Monster$RF_INVUL (64), which will make the monster invulnerable and not attack a player. The second task (6) is monster HP. We set the monster's HP to 200, which is a fair amount higher than the 40 HP the monster comes with by default. You can see the full list of settings accepted by a monster [here](Dev | Monster Setting Sheet)

![](http://jasx.org/lsl/got/media/github_wiki/05_spawn_skeleton.jpg)

Now all you have to do is add and test (testSpawn n 1) you should notice the monster will ignore players.