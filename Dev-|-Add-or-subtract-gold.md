Adding gold is simple. Just use the Bridge$addGold(uuid, (int)copper, (str)callback); method. Add 1 gold to owner:
<pre>
Bridge$addGold(llGetOwner(), 100, "");
</pre>

For a purchase, the HUD will validate and return 0 if a transaction failed. A simple way of creating a transaction which costs 5 silver is:
<pre>
Bridge$addGold(uuid, -50, "myItem");
</pre>

Then in linkmessage handler:
<pre>
if(method$isCallback){
    if(METHOD == BridgeMethod$addGold && SENDER_SCRIPT == "got Bridge"){
        // Callbacks 0 if player had insufficient funds
        if(l2i(PARAMS, 0) == 0){
            Alert$freetext(id, "I don't have enough money.", FALSE, TRUE);
        }
        // Otherwise the first param is the nr of copper added or subtracted 
        else{
            // Transaction successful, deliver item here or something
            string item = CB;
        }
    }
}
</pre>