I'm assuming you've read the tutorial on [descriptions](Tut | Descriptions). Let's make a goblin that will patrol a path through a simple monsterscript.

Spawn a cock goblin as per usual and position him where he should start. I'm not gonna tweak any of his abilities, just make him patrol, so his description will look like:

`$[["SC","ms GoblinPatrol"]]`

IMG1

Add it

IMG2

Now make a new script, name it ms GoblinPatrol, make it full perm, set it to not running. Open from  your devkit templates ms MonsterScript and copy the script over to ms GoblinPatrol. I'm going to remove the content from timerEvent and remove listen. In onEvt on the bridge init event I'll put multiTimer(["WALK", 0, 1, FALSE]);

The full script should now look something like:
<pre>
#define USE_EVENTS
#include "got/_core.lsl"
list PLAYERS;

onEvt(string script, integer evt, string data){
    // The template script says "got Bridge", but it should be "got Portal"
    if(script == "got Portal" && evt == evt$SCRIPT_INIT){
        PLAYERS = llJson2List(data);
        multiTimer(["WALK", 0, 1, FALSE]);
    }
}
timerEvent(string id, string data){
    
}
default
{
    state_entry()
    {
        raiseEvent(evt$SCRIPT_INIT, "");
    }
    timer(){multiTimer([]);}
    #include "xobj_core/_LM.lsl"
    #define LM_BOTTOM  
    #include "xobj_core/_LM.lsl" 
}
</pre>

Compile the script for now and minimize it. Then say "walkpad" in chat to spawn a walk designer. I'll copy the goblin's position and rotation and paste into the walkpad so they have the same root position and rotation. Then touch the walkpad. You should see "start pos SET"

Now edit both the goblin and walkpad at the same time to move the goblin to where you want it go to. It will go in a straight path. Then touch the walkpad and you will get "1 nodes set". 

IMG3

We also need him to walk back, but first we need him to rotate quickly, because the rotation is tweened between nodes. 

IMG4

Now we move him back to the starting position. I'll use ctrl+z on both walkpad and the goblin, and then rotate him and click the walkpad again.

IMG5

Now all I need to do is rotate him back to his original state and touch again. 4 nodes should be set. Now say "WA" in chat and you will get some output with a list you can put into keyframed motion.

IMG6

We'll do just that.
<pre>
#define USE_EVENTS
#include "got/_core.lsl"
list PLAYERS;

onEvt(string script, integer evt, string data){
    if(script == "got Portal" && evt == evt$SCRIPT_INIT){
        PLAYERS = llJson2List(data);
        multiTimer(["WALK", 0, 1, FALSE]);
    }
}
timerEvent(string id, string data){
    if(id == "WALK"){
        llSetKeyframedMotion([
         <2.90126, 0.00000, 0.00000>,NormRot(<0.00000, 0.00000, 0.00000, 1.00000>),2.911111,
         <0.00000, 0.00000, 0.00000>,NormRot(<-1.00000, -0.00017, 0.00000, 0.00017>),0.111111,
         <-2.90126, 0.00000, 0.00000>,NormRot(<-0.00017, 0.00000, 0.00017, 1.00000>),2.911111,
         <0.00000, 0.00000, 0.00000>,NormRot(<1.00000, 0.00000, 0.00000, 0.00000>),0.111111
        ], [KFM_MODE, KFM_LOOP]);
    }
}
default
{
    state_entry()
    {
        raiseEvent(evt$SCRIPT_INIT, "");
    }
    timer(){multiTimer([]);}
    #include "xobj_core/_LM.lsl"
    #define LM_BOTTOM  
    #include "xobj_core/_LM.lsl" 
}
</pre>