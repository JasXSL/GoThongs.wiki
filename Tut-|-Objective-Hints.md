You can use the _MAIN script to add objective hints to a HUD. Objective hints is the little scroll that appears next to your abilities in certain levels.

If you want to use objectives, then take a look at the evt == LevelEvt$LOAD part of the _MAIN event listener:

<pre>
else if(evt == LevelEvt$load){
    integer debug = (integer)j(data,0);
    if(j(data,1) == JSON_INVALID){
        BFL = 0;
        // Here we add the objectives
        runOnPlayers(targ, GUI$toggleObjectives(targ, TRUE);)
    }
}
</pre>

GUI$toggleObjectives accepts 2 arguments: (key)target, (bool)show_objective_button

Now obviously we want to return something when a player click the button on their HUD, so we'll add a new if statement to the event listener within if(script == "got Level")

<pre>
else if(evt == LevelEvt$fetchObjectives)
    updateObjectives(data);
</pre>

Now we need to create an updateObjectives(key id) function:
<pre>
updateObjectives(key id){
    // Send to all players by default
    list p = PLAYERS;
    // But if ID is a key, then send only to that player
    if(id)p = [id];
    
    // This is an example of selecting the text to output
    string text = "Find a key";
    if(BFL&BFL_KEY_TAKEN){
        text = "Find somewhere to use the key.";
    }
    // Output the objectives to selected players
    list_shift_each(p, targ,
        Alert$freetext(targ, text, FALSE, TRUE);
    )
}
</pre>

If ID is a proper formatted key, then the function will only send the text to the ID (used when a player clicks). If we at any point in our _MAIN script want to output the objectives to all players (such as when the players complete an objective), we can simply do updateObjectives("");

You'll have to write the middle part where you select the current objective yourself. But it shouldn't be too difficult.

If you need an example of a full _MAIN script to look at: Check out all 3 MQ03 stages. Their code is open source and fully commented.