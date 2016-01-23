Go to [http://jasx.org/lsl/got/](http://jasx.org/lsl/got/) and log in. Pick your mod, click + New Land. Then at the top select a world map you want to extend.

Now you probably want to create a custom icon. Use print screen or something like that to copy your world map into photoshop or whatever image editor you use. Then draw yourself an icon somewhere.

![](http://jasx.org/lsl/got/media/github_wiki/07_boat.jpg)

Copy the image and paste in a new file, make sure you leave some space around the edges. Then double the width of the canvas so that you can fit two images in there.

![](http://jasx.org/lsl/got/media/github_wiki/07_canvas.jpg)

This is the finished sprite sheet. I'll upload it to imgur or some other image host that allows hotlinking.

![](http://jasx.org/lsl/got/media/github_wiki/07_layers.jpg)

Now go back to your mod and hit new icon under land icons. Name it whatever, though I suggest you prefix it with your mod. Paste the link and as width/height use the size of your sprite. Usually the height is the same as the spritesheet you made and half the width. 50:50 in my case. You can leave the rest empty for now. Later on you will be able to make cooler animated icons but SL currently only supports 2 frames. Hit insert.

![](http://jasx.org/lsl/got/media/github_wiki/07_editor.jpg)

Now go back to your mod and go into the land extension manager for Breezy Mounds again. Click the Insert new landmark dropdown and select your landmark. It will get added to the center of the map. Click and drag your landmark into position. 

![](http://jasx.org/lsl/got/media/github_wiki/07_boat_center.jpg)

Be careful to not drag another landmark as you will then override it's default position in the offical game. Set an ID of the landmark if you want or just leave it blank. The ID is purely for extension purposes. The name is the label players will see when hovering over it. Go to land takes the player to another area of the map or a sub-area. Offer quest will offer a quest. Change icon lets you change the icon. Hide if quest completed will hide the landmark if the quest bound to Offer Quest is completed. Hide indefinitely lets you hide official landmarks.

![](http://jasx.org/lsl/got/media/github_wiki/07_settings.jpg)

Save, then load up GoThongs in SL. Go to the mods page and make sure you have enabled your own mod.

![](http://jasx.org/lsl/got/media/github_wiki/07_enablemod.jpg)

The icon should now be added to the world map. Since you didn't make any changes in the extension manager other than adding your landmark, any official changes made will not be overridden by your mod!

![](http://jasx.org/lsl/got/media/github_wiki/07_done.jpg)