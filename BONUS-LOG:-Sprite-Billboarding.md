It has been a long time since I've posted a little wiki post, so today we're going to talk about one of my favorite visual techniques: sprite billboarding!

Sprites are 2D images used in video games that get displayed to the player. Unlike a texture, which gets displayed on a surface, a sprite usually just gets displayed on its own. 

![A gif of the fighting game Cyberbots, which features sprite-based characters.](https://www.fightersgeneration.com/news2022/char2/jin-saotome-blodia-cyberbots-gif.gif)

In most 2D games, characters and other objects get represented by animated sprites! Each frame is taken from a "sprite sheet" that contains a lot of frames of animation.

Of course, with the advent of 3D gaming, models with textures create a more convincing visual and are often less expensive to animate! That means we can do away with sprites outside of 2D games, right? Ha ha...

[WRONG!!!](https://youtu.be/T7pBojhvnao)

And it makes me sad you'd even think so!

In early 3D games, it was actually a lot more manageable on the hardware to display 2D sprites in a 3D space than it was to render 3D models! Many games, like _Super Mario Kart_ or _Doom (1993)_ wanted to display a lot of different objects on hardware that really couldn't handle it. These games used a technique called billboarding!

Billboarding works in a pretty simple fashion: when a player is looking at a billboarded sprite, they either see the sprite displayed to always face the player, or the sprite simply acts like a 2D plane in the 3D environment. Sometimes it'll work as a combination of the two: in some versions of _Doom_, sprites would rotate around the Y-axis, but not otherwise. This would cause sprites to "flatten" when looked at from above.
