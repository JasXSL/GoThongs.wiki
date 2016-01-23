A monster dialog can be implemented in any way, but I suggest making use of the SL URI and chat links. 

To start off, you have to listen to two channels. 0 for regular chat and whatever for the chat links. I'm going to go with 10. We'll put this in the state_entry of our monster script.

`llListen(0, "", "", "");
llListen(10, "", "", "");`

Now we'll move onto the start of the listen event:

`listen(integer chan, string name, key id, string message){`
`integer pos = llListFindList(PLAYERS, [(string)llGetOwnerKey(id)]);`
`if(pos == -1)return;`

This will make sure that only the players can trigger the messages.

Next I'm going to start off by converting all spaces into underlines (as you can't use spaces in chat links) 

`string msg = implode("_", explode(" ",llToLower(message)));`

Now we can just check for whatever messages we accept, like
<pre>
if(msg == "good, thank you"){
    llSay(0, "That's good to hear!");
}
else if(msg == "not so good"){
    llSay(0, "Well that sucks.");
}
</pre>


Finally we need to output the initial message to the user, you'll have to decide how to do this yourself as each implementation will be different. A trigger that sends a message from the _MAIN Script is a popular alternative, or maybe a sensor or interaction? In any case, you can use the URI for chat links like this:

llSay(0, "Hello there, how are you? | [secondlife:///app/chat/10/good,_thank_you good, thank you] | [secondlife:///app/chat/10/not_so_good, not_so_good]");

This will let the monster respond when the player clicks either the chat link or says the chat link messages in local chat.

If you need a full implementation example, you can look at ms Gimp in MQ03_1 - Cabin on how the goblin gimp event there was handled. It's fully commented.
