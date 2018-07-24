### Install DB0
GoThongs uses XOBJ shared media. Which means that you will need a DB0 prim:

1. Create a new standard SL cube. 
2. Name it DB0
3. Set the following object parameters
  * Path cut: 0.15
  * Hollow: 20
4. Link the prim to your quest cell. Make sure it's the last item that was linked.
5. Drop the level scripts from the GoThongs dev kit into the root prim of the cell.
6. Say in chat **while wearing the HUD**: debug got Level
7. The level should hopefully update all the scripts and tell you that x players have joined.

**Please note that you HAVE to wear the GoThongs main HUD along with the devtool**

### Set spawn locations
GoThongs supports 2 player coop, so we will need to place down spawn locations. 

1. Wear the Got dev HUD.
2. Click P1 on the HUD and wait for the P1 text to spawn.
3. Sit on the P1 object and move it into position where player 1 starts. Rotation is not saved, only position.
4. Do the same with P2 for player 2.
5. Say in chat: add
6. Wait 10 sec until the items have been saved.
7. Say: stats
8. If the spawn points are not listed, say in chat: "debug got Level", wait for the level to refresh and then try add again.

### Tutorials
Please see the wiki main page for tutorials on how to add things to your level.

If you want to test your newly create cell you can just say "load live". The only difference between this and playing live is that once you reach the exit you will just receive "celltest complete". Once you're satisfied with all the individual cells, you can test play the entire quest. First off go to jasx.org/lsl/got and find your mod and the quest. At the bottom of the quest editor is a "Start quest on my character" button you can get to start the quest on your character.

Now before you hit the continue button from your HUD, you need to [package your mod](Dev%20%7C%20Submit) and install it on your HUD. 