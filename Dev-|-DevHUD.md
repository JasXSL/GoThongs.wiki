### Install DB0
GoThongs uses XOBJ shared media. Which means that you will need a DB0 prim:

1. Create a new standard SL cube. 
2. Name it DB0
3. Set the following object parameters
  * Path cut: 0.15
  * Hollow: 20
4. Link the prim to your quest cell. Make sure it's the last item that was linked. **If you change the links in your cell you will have to unlink and re-link the DB0 prim to make sure it stays as the last prim**
5. Drop the level scripts from the GoThongs dev kit into the root prim of the cell.
6. Say in chat while wearing the HUD: debug got Level
7. The level should hopefully update all the scripts and tell you that x players have joined.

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

### Add a monster
Also change settings
_Info here_

### Create a custom prop
_Info here_

### Use a template
_Info here_

### Add a custom script to an asset
_Info here_

### Creating a level runtime script
_Info here_
