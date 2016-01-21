To add water, rez out the WATER object from the dev kit. Position and scale it to your liking and change it's name to something unique like "WATER 01".

![](http://jasx.org/lsl/got/media/github_wiki/02_water_rez.jpg)

Take a copy of the water object and drag it into the level's inventory.

![](http://jasx.org/lsl/got/media/github_wiki/02_water_inventory.jpg)

Say "add" to add it to be spawned when the level starts. If the level didn't add 1 custom asset, you messed up somewhere and should check your added assets and monsters by saying listAssets or listMonsters. See the monster adding tutorial on how to handle that.

![](http://jasx.org/lsl/got/media/github_wiki/02_add.jpg)

To test the water I'll say "Yes Close" to immediately close all spawned assets, then listAssets to see which index my water is at, this time 1. Then say testAsset 1 1 to load it live. As you can see, the water prim got renamed to "WATER" which is what the primswim code looks for.

![](http://jasx.org/lsl/got/media/github_wiki/02_done.jpg)

Water is basically just any phantom box shape named WATER. You can check out [this](https://github.com/JasXSL/SL-XOBJ/blob/master/xobj_core/classes/jas%20Interact.lsl) script for more information on interactive descriptions.