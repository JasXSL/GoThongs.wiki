There are two ways of handling interactivity. I find the first one to be the easiest as it offloads most of the code to the _Main script. This makes it easier if you need to go in and change code later on. A good example of a direct scripted event is used in potions. So check out [that tutorial](https://github.com/JasXSL/GoThongs/wiki/Tut%20%7C%20Potion) as well.

## Adding a key
Let's create a key. We name it "Key" and set the description to:

`D$Take Key$$LVIN$KEY1`

![](http://jasx.org/lsl/got/media/github_wiki/03_key.jpg)

D$Take Key means the HUD popup description is "Take Key". LVIN$KEY1 means that when a player interacts with the object, an event will be raised in the _MAIN script.

We'll drop the got Portal script into the object since it's a spawnable asset. Then a generic got LocalConf.

<pre>
/*

    The asset description should contain LVIN$<AssetName> set
    Sub-prims can use description "ROOT" to automatically redirect interact to the root prim
    
*/
#define USE_EVENTS
#include "got/_core.lsl"

integer BFL;
#define BFL_INTERACTED 1

// Put code that should be run on interact success here
interactSuccess(){
    // If we've already ben interacted with, return just to make sure it doesn't interact multiple times
    if(BFL&BFL_INTERACTED)return;
    BFL = BFL|BFL_INTERACTED;
    
    // Trigger a key pickup sound    
    llTriggerSound("efd1d995-f589-0182-fc19-4d543886761d", 1);
    
    // Kill off the key
    llDie();
}

// Put code that should be run on interact failure here
interactFail(){
    
}


default
{
    // Just in case
    on_rez(integer mew){llResetScript();}
    
    // Limit memory use
    state_entry(){memLim(1.5);}
    
    // STDIN
    #include "xobj_core/_LM.lsl"
    
    // If we received an interaction method
    if(METHOD == LocalConfMethod$stdInteract){
        // Argument 1 is (bool)success
        if((integer)method_arg(1)){
            interactSuccess();
        }else{
            interactFail();
        }
    }
    #define LM_BOTTOM  
    #include "xobj_core/_LM.lsl"  
}
</pre>

Let's pick up the key and drop it into the object's inventory. 

![](http://jasx.org/lsl/got/media/github_wiki/03_key_inv.jpg)

Then let's say Spawn Key to spawn the key and position it, then add it as usual.

![](http://jasx.org/lsl/got/media/github_wiki/03_key_add.jpg)

I'm going to add a flag to the top of the script called BFL_KEY_TAKEN which will be used later on when we add a door.

![](http://jasx.org/lsl/got/media/github_wiki/03_top_flag.jpg)

In the _MAIN script we go and look in the LevelEvt$interact event and check if the task was "KEY1" (remember from the description). We'll set the BFL_KEY_TAKEN flag and set success to TRUE. Success set to TRUE will cause the key localconf to run interactSuccess() which will play a sound and delete the key.

![](http://jasx.org/lsl/got/media/github_wiki/03_event_listener.jpg)

## Adding the door
