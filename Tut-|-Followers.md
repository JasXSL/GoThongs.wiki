Followers require an additional script loaded from the HUD, and an additional monsterscript to drive the follower. You can do this by adding a block with ["HSC","got Follower"] to the description array. Here's an example on how to set one up:

## Basic setup
Spawn the monster the usual way, and set the description to the following: 
`$[["HSC","got Follower"],["SC","ms Follower"],[16,1]]`

Within the root prim of the cell, create a standard monsterscript and name it "ms Follower". You can use the template script "ms Monsterscript" from the devtool examples.

Here's a breakdown on what the description means:
* ["HSC","got Follower"] - Request the follower runtime script from the HUD, making sure it's up to date
* ["SC","ms Follower"] - Request a monsterscript to be remoteloaded from the cell itself.
* [16,1] - Set the team of the monster to PC (so it follows you)
* In addition, you might want to add [0,32] to prevent the monster from dying. 32 is the Monster$RF_NO_DEATH flag, which will make the monster go down for 15 sec when dying, similar to what players do.

Obviously you can add any settings you like to the monster description, but this is the recommended essentials.

## ms Follower
Edit the onEvt function of ms Test. It should look like this:

    onEvt(string script, integer evt, list data){
        if(script == "got Portal" && evt == evt$SCRIPT_INIT){
            // Here we get the players currently playing as a list
            PLAYERS = data;
        }
        // Monster has been initialized, now we can enable the follower
        else if(script == "got Monster" && evt == MonsterEvt$confIni){
            Follower$enable(llGetOwner(), 0.75, 0);
        }
    }

The script will wait until the monster script has received the configuration and started. Then enable the follower. Follower$enable expects 3 arguments:

1. (key)target - A uuid of the target the monster should follow. Can be an agent or a prim. If a prim, keep in mind positive Z is forward (all official monsters already point Z forward). This is important if the follower isn't positioning itself properly.
2. (float)distance - Distance from target to try following.
3. (float)angle - Angle relative to the target to stay at. 0 = right behind the target. PI_BY_TWO = To the left of the target, -PI_BY_TWO = to the right of the target, etc.

You can obviously enable/disable the follower anywhere in your script.

Now when you spawn the follower through the quest, it should immediately enable follower mode.

## Closing thoughts
Check out the header file for got Follower for events and methods. Edit the MQ06_2 cell to see how Red is set up.