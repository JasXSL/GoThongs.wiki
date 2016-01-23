**Make sure you have installed XOBJ and the GoThongs libraries.**

A wearable thong is a prim that you wear in SL while playing. The thong will change colors (and some will jiggle, but we won't cover that in this tutorial) when you take damage. It's also where spell particles come from. In this tutorial we'll cover what you need to set one up. What you need is:

* CustomThongScript from the dev kit template scripts.
* got ThongMan from the dev kit template scripts.
* A moddable thong mesh with textures. Make sure to grab a copy as the changes in color and show/hide will break any current settings.

Create a box and link it up to your thong. The box should be the root prim. Name the box whatever you like. Name the thong link: Main1

![](http://jasx.org/lsl/got/media/github_wiki/08_thong_setup.jpg)

Drag CustomThongScript into the root prim and open it up. At the top you have color, glow, diffuse, bump, specular settings that you need to set up for your thong.

Compile the script and drop got ThongMan into the root prim. Make the root prim fully invisible. Attach your thong (preferably to pelvis). Using edit linked parts you can align the thong. The particles will be coming from the root prim, and any prim named "Main1", "Main2"... in the linkset will have their colors changed when you take hits.

![](http://jasx.org/lsl/got/media/github_wiki/08_script.jpg)