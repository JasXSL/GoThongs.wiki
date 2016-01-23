So you've finished scripting your cell and now you want to link it up so that the player can advance to the next one. The popular way is to have a door that has to be interacted with by all players before continuing. Some boss fights will auto complete for all players. Let's see how both are done!

## Exit door
First off we create a door and set the description to 

`D$Exit$$LVIN$EXIT`

This will show an "Exit" interact message for the players. When interacted with it will cause an interact event to be raised in the _MAIN script. We'll have to capture this event. The _MAIN script that came with the dev kit should already have a section that looks like this:
<pre>
// Player has interacted with the exit
if(task == "EXIT"){ 
    if(~BFL&BFL_EXIT_AVAILABLE){
        // Exit not available, tell the player
        Alert$freetext(player, "Can't use this right now.", TRUE, TRUE);
     }else{
         // Exit is available, mark player as finished
         Level$setFinished(player, 0);
     }
}
</pre>

You should generally have some event in the level that sets the BFL_EXIT_AVIALABLE flag to prevent players from just teleporting to the exit and interacting with it. Such as having some monsters near the exit that have to be killed. The important part is Level$setFinished(player, 0); which sets that (key)player has completed the level.

## Auto exit

After defeating a boss you can just run Level$setFinished(-1, 0); to complete the level for ALL players. 
