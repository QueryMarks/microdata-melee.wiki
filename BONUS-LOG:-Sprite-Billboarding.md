It has been a long time since I've posted a little wiki post, so today we're going to talk about one of my favorite visual techniques that is technically (for now...?) unrelated to the fighting game repository on which it is posted: sprite billboarding!

Sprites are 2D images used in video games that get displayed to the player. Unlike a texture, which gets displayed on a surface, a sprite usually just gets displayed on its own. 

![A gif of the fighting game Cyberbots, which features sprite-based characters.](https://www.fightersgeneration.com/news2022/char2/jin-saotome-blodia-cyberbots-gif.gif)

In most 2D games, characters and other objects get represented by animated sprites! Each frame is taken from a "sprite sheet" that contains a lot of frames of animation.

Of course, with the advent of 3D gaming, models with textures create a more convincing visual and are often less expensive to animate! That means we can do away with sprites outside of 2D games, right? Ha ha...

[WRONG!!!](https://youtu.be/T7pBojhvnao)

And it makes me sad you'd even think so!

In early 3D games, it was actually a lot more manageable on the hardware to display 2D sprites in a 3D space than it was to render 3D models! Many games, like _Super Mario Kart_ or _Doom (1993)_ wanted to display a lot of different objects on hardware that really couldn't handle it. These games used a technique called billboarding!

![A gif of Doom (1993) gameplay. Enemies exist in the 3D environment using 2D sprites, with 8 animated rotations.](https://miro.medium.com/v2/resize:fit:1272/1*08ZZ7M2_Zq3A1qpgRpBibQ.gif)

Billboarding works in a pretty simple fashion: when a player is looking at a billboarded sprite, they either see the sprite displayed to always face the player, or the sprite simply acts like a 2D plane in the 3D environment. Sometimes it'll work as a combination of the two: in some versions of _Doom_, sprites would rotate around the Y-axis, but not otherwise. This would cause sprites to "flatten" when looked at from above.

In a lot of games, like _Doom_, sprites also have sets of rotations manually drawn and animated. These rotations turn based on the way the object the sprite represents is facing relative to the player!

Some other games, like _Super Mario 64_, mix billboarded sprites with 3D models. This can be somewhat disorienting in corner cases, such as how billboarded sprites might clip through objects based on the camera.

![A gif of a Super Mario 64 tree passing through Mario due to sprite billboarding.](https://64.media.tumblr.com/1994e760d34dfb60ba80ab077246d688/tumblr_p4q0cnEDdI1rrftcdo1_400.gifv)

In other cases, though, the billboarded sprites could create more convincing spheres than low-polygon models were able to at the time, and even combine limb-by-limb to create creatures! King Bob-Omb, shown below, is actually made up of multiple circle sprites.

![King Bob-Omb, from Mario 64, walks towards the camera. His character model is made up of many billboarded sprites.](https://hub.jmonkeyengine.org/uploads/default/original/4X/b/b/7/bb7f1df571a3e8789584c4b958d648eea8b83ec8.gif)

Even in recent times, billboarded sprites have a lot of utility. A recent adventure game _ENA: Dream BBQ_ has a mix of 2D and 3D animated characters. The characters animated in 2D use billboarded sprites in dialogue cutscenes and while navigating the map.

![Ena, the main character of the game, looking at the camera during a cutscene.](https://i.redd.it/20aaf2kwexse1.gif)

I've had some experience with billboarded sprites myself! I've made some before for a _Doom_ full conversion mod, _Mega Man 8-Bit Deathmatch_:

![rain woman spin](https://github.com/user-attachments/assets/167811b9-d55a-4da7-81da-3ac6ff68e15f)

...and even included some in a VR project for a class last semester, featuring zombie enemies that'd attack the player.

![zombie_walk](https://github.com/user-attachments/assets/86ac79de-5772-4de7-b896-daa580a0b604)

Thankfully, it wasn't too disorienting!

I hope people continue using billboarded sprites for a long time. They're a lot of fun to interact with, and pretty stylish, too! I'm glad that they're still going strong.

Thanks a bunch for reading! Go play some games with outdated graphics for me!

\- Ethelyn