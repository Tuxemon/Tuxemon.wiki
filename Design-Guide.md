*NOTE: This page is a work in progress as Tuxemon's design style evolves*

# Spriting

Monster sprites, after the monster designs themselves, are at the heart of what makes a good monster training game. The quality of spriting, both in-combat sprites as well as the world and map tiles, can make or break a game. Because of this, the Tuxemon project has some guidelines on helping ensure that this level of quality is held to some standard for inclusion in the official project. Note that these standards are only upheld for the official project. Forks of the Tuxemon project can include any sprites you wish and can be subject to the standards of the maintainer of that fork.

With that out of the way, if you would like to see what has already been done, or wish to contribute, check out one of these pages:

* [Design Guide (this page)](Design-Guide)    
* [Contributing Art](contributing-art)    
* [Current Creatures](Current-Creatures)
* [Creating Creatures](creating-creatures)    
* [Creating Tilesets](creating-tilesets)    
* [Creating Technique Animations](creating-technique-animations)

## In-Battle Sprite Guidelines
### Getting Started
[Spriting tutorial link](http://the-godlings-rapture.deviantart.com/art/Spriting-Fakemon-Tutorial-V-3-280927794)

With enough time and practice, anyone can make sprites. There are many free and open source tools available that you can use for creating sprites. Many use [GIMP](https://www.gimp.org/) or [Aseprite](http://www.aseprite.org/), but even a basic paint program will work fine.

Your first attempts at spriting may be met with criticism, but this criticism should be viewed constructively to help make your sprites better. Ignore the people who say "it's garbage" and take the advice of the others where you can. No one can sprite perfectly at first. 

### Style
Tuxemon sprites should be created with minimal highlights and dithering. The color limit for a sprite should be 16 unique colors: transparency, white, black, and 13 other colors. If black or white is not being used, then that color space can be used for an extra color. New art should adhere to the palette in this image, which can also download this palette as a GPL file [here](http://www.tuxemon.org/files/Tuxemon.gpl):     

![Need a graphical web browser.](https://i.imgur.com/6CkNRC9.png)

If the palette lacks a color you need, mention it on the forums! Alternatively, artwork colors can be converted to fit the Tuxemon palette by using the [PySNESify](https://github.com/ShadowApex/pysnesify) utility, which will change each pixel color to its closest color available from the SNES/GBA era platforms.

All sprite images should also be saved as .png files. The PNG format is a lossless image format that will make sure that your images do not degrade in quality when you save them.

When creating your sprite, ensure that it is not facing you head-on. All monster sprites should be facing in way that makes it look like they are facing their opponent.

### Sizing
Both front sprites and back sprites have a limit of 64x64 pixels, but very few should get close to that. Only large monsters should reach this full size limit. Monsters that are physically smaller should have smaller sprites, so they look smaller in comparison to the larger monsters in the game.

In general, creatures fit in a box of one of the following sizes: 40x40px, for small creatures, 48x48px, for medium creatures, 56x56px, for large creatures, and 64x64px, for very large creatures. 

![](http://tuxemon.referata.com/w/images/sizes.png) (http://tuxemon.referata.com/w/images/sizes.png)

### Dithering
As mentioned in the style section, sprites should use a minimal amount of dithering. Here is an example of too much dithering compared to one with minimal dithering:

![](https://i.imgur.com/Q1EJDgZ.png)

### Outlining
Monster sprites should try using "selective outlining" for your monster's outlines, instead of black lines, like this:    
![](http://i.imgur.com/Wy2dNeD.png)

When creating outlines, you should also try to avoid using "jaggies" in the outline:    
![](http://i.imgur.com/S2dbRxm.gif)

You should also try and avoid using too much anti-aliasing. You only want to use as much AA as is necessary to smooth the edge. If you use too much, the edges can look blurry, and you lose the crispness of the line.
![](https://i.imgur.com/SQu3W0U.png)

These examples come from [this tutorial](http://pixeljoint.com/forum/forum_posts.asp?TID=11299) which has a lot of great spriting tips that recommend these things.