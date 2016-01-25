A boss fight can be a strong monster, multiple strong monsters, waves of monsters or just some task you need to do. In this tutorial I'm going to teach you the basics of a boss fight.

First off. You want to configure the boss with the [monster settings in the description](Dev | Monster Setting Sheet). Monster$RF_IS_BOSS will show the big boss health bar on the HUD. Keep in mind that at the moment of writing, only one boss health bar can be shown, which is why the goblin bosses don't use it. 

If your boss is more of a fight against the arena you can toggle the boss health bar by GUI$toggleBoss(player, texture), "" as texture will turn it off. Use GUI$bossHP(player, perc) where perc is between 0 and 1 and corresponds to the "boss" health.

You'll also probably want to set the monster's HP to a high value (1000-2000), also through the description conf. To add mechanics to an arena or a boss, you also probably want to add a [monsterscript](Tut | Monsterscript) to it to handle some of it's abilities. That being said, I suggest handling the actual mechanics of the fight through the _MAIN script.

Let's take a look at the _MAIN script for the goblin fight. I have all the mechanics defined as integers for last trigger, and a preprocessor definition for cooldowns:
<pre>
// Combat mechanics
#define CD_HEALSHROOM 30
integer MECHANIC_HEALSHROOM;    // Require timmy alive
#define CD_CUMSPIN 15
integer MECHANIC_CUMSPIN;       // Require flailer alive
#define CD_COCKSHROOM 15
integer MECHANIC_COCKSHROOM;    // Require shaman alive. Once shaman dies, set a timer every 2-3 sec to increase arousal
</pre>

When the battle starts (you can tie an event listener for aggro in the monsterscript) I set a repeating timer to check mechanics:

`multiTimer([TIMER_MECHANIC_UPDATE, "", 5, TRUE]);`

Each 5 sec I run the function "runMechanic()" which will run one mechanic. Simply put the function may look like this:
<pre>
runMechanic(){
    integer time = llGetUnixTime();
    
    // Checks if Timmy (the helpful goblin) is alive, and if the last use of MECHANIC_HEALSHROOM plus cooldown is less than unix time
    if(MECHANIC_HEALSHROOM+CD_HEALSHROOM<time && BFL&BFL_TIMMY_ALIVE){
        // Set the cooldown
        MECHANIC_HEALSHROOM = time;
        // Spawn a healshroom at a random location
        _portal_spawn_std("Heal Shroom", llGetPos()+<llFrand(4)-1,llFrand(6)-3,.5>, llEuler2Rot(<0,PI_BY_TWO,0>), <0,0,-4>, FALSE, FALSE, TRUE);
    }
    
    // If Jizble is still alive and the last use of MECHANIC_CUMSPIN plus cooldown is less than current time
    else if(MECHANIC_CUMSPIN+CD_CUMSPIN<time && ~BFL&BFL_FLAILER_KILLED){
        // The Jizble monsterscript listens to ANIM_FLAILER_CAST, and when it's received he spins around and spawns the visual effect
        llRegionSay(80085, "ANIM_FLAILER_CAST");
        // Set cooldown
        MECHANIC_CUMSPIN = time;
    }
    // If the Sizzble is still alive and the shroom is off cooldown
    else if(MECHANIC_COCKSHROOM+CD_COCKSHROOM<time && ~BFL&BFL_SHAMAN_KILLED){
        // Set cooldown
        MECHANIC_COCKSHROOM = time;
        // Trigger a casting animation on sizzble
        llRegionSay(80085, "ANIM_SHAMAN_CAST");
        // Spawn one mushroom at a random location per player in the level
        runOnPlayers(targ,
            _portal_spawn_std("Mushroom Tent", llGetPos()+<llFrand(4)-1,llFrand(12)-6,.4>, llEuler2Rot(<0,PI_BY_TWO,0>), <0,0,-4>, FALSE, FALSE, TRUE);
        )
    }
    
    // Shaman dead, spawn at random location
    else if(MECHANIC_COCKSHROOM+CD_COCKSHROOM+10<time && BFL&BFL_SHAMAN_KILLED){
        // Spawn mushrooms but more rarely
        MEHCANIC_COCKSHROOM = time;
        runOnPlayers(targ,
            _portal_spawn_std("Mushroom Tent", llGetPos()+<llFrand(4)-1,llFrand(12)-6,.4>, llEuler2Rot(<0,PI_BY_TWO,0>), <0,0,-4>, FALSE, FALSE, TRUE);
        )
    }
}
</pre>

All the little mechanics can be written by simply using a portal and the FX system. If you want examples you can just take a look at existing levels, all the code is open source. 

Finally after both the goblins in the fight have been defeated, we run Level$setFinished(-1, 0); which will clean up any spawned portal objects and mark the level as completed.