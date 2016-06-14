# Making a Creature #
This is a guide to creating your own creatures for the Tuxemon open source monster battling game. We are pretty tolerant of designs that vary from these specifications, and we're always happy to help out with advice and feedback.

You don't have to do all of these steps yourself! Just post whichever you feel like doing [in the forum](https://forum.tuxemon.org/), and we might be able to find someone to help fill in the rest. 

**Contents**
* [Design](#design)
  * [Mechanical Conceit](#mechanical-conceit)
  * [Name](#name)
  * [Type(s)](#types)
  * [Evolutions](#evolutions)
* [Graphic Design](#graphic-design)
  * [Software](#software)
* [Sprites](#sprites)
  * [Software](#software-1)
  * [Battle Sprites (Front and Back Sprites)](#battle-sprites-front-and-back-sprites))
    * [Sizes](#sizes)
    * [Tutorials](#tutorials)
  * [Face Sprites](#face-sprites)
* [Rules](#rules)
  * [Techniques](#techniques)
* [Other Details](#other-details)
* [Distribution](#distribution)
  * [Directly adding them to the Tuxemon game](#directly-adding-them-to-the-tuxemon-game)

## Design ##
It is difficult to provide concrete advice for the design of a tuxemon. Look at other monster battling games, especially Pokemon, and think about:

* What the creatures are based on: puns (like Farfetch'd), obscure animals, animals with an elemental twist, etc. 
* How they are represented: How detailed are they? How are complex concepts communicated in simple shapes? How cute are they? Is there a difference between how basic Pokemon, first stage Pokemon and second stage Pokemon are depicted?
* What is added to the Pokemon to make it distinctive, appealing and iconic
* What is missing from Pokemon that might be added to other cartoon creatures: What is the Pokemon style?

[blazeknight-94's tutorial](http://blazeknight-94.deviantart.com/art/Fakemon-Tutorial-283276446) describes six origins:

* Logical associations
* Shape associations
* Cliches
* Behavioural associations
* Famous character tributes
* Puns

[FrozenFeather's eye chart](http://frozenfeather.deviantart.com/art/eye-chart-251804495) could be useful.

### Mechanical Conceit ###
It is also possible to start your design from the other direction: choose a mechanical role that you want the creature to play in battle, and then design it from the bottom up. 

This is the approach of the [Create-a-Pokemon project](http://www.smogon.com/cap/).

### Name ###
There are no hard-and-fast rules for names, but consider:

* Tuxemon on the same evolutionary chain often have similar names
* Names are often based on puns or references
* Names are often compounds of two different words

[blazeknight-94's tutorial](http://blazeknight-94.deviantart.com/art/Fakemon-Tutorial-283276446) describes four naming conventions:

* Pure word associations
* Clever word associations
* Anagrams
* Saying misspellings

### Type(s) ###
In Tuxemon, there are five types, and a tuxemon can belong to one or two of them:

* **Fire:** Includes creatures associated with energy, like electricity and heat, dragons and other legendary beings, and poison.  
* **Water:** Includes creatures associated with the sea, lakes and swamps, ice and snow, the weather, and fish and amphibians. 
* **Wood:** Includes creatures associated with plants, lichen and fungi, forests, the natural environment, the wind and flying, and the wilderness. 
* **Earth:** Includes creatures associated with the ground and underground, dirt and soil, mountains and rocks, caves, and ancient and buried things.
* **Metal:** Includes creatures associated with steel, darkness, mechanical and robotic things, psychic powers and other unnatural things, humankind, and the undead.

The origin of the five types is the [Wu Xing of Chinese mysticism](https://en.wikipedia.org/wiki/Wu_Xing).
![](http://www.macrobiotics.co.uk/articles/images/five-elements.jpg)

### Evolutions ###
A creature can have any number of evolution options. However, it will typically not evolve more than twice. For example, Botbot can evolve into Beaverbot, Fishbot, Petbot or Monkeybot. However, once it's evolved into one of those, it cannot evolve again. 

An unevolved tuxemon is in its "basic stage". A tuxemon that has evolved once is in its "first stage"; if it has evolved twice, it is in its "second stage". 

Evolution can result from the tuxemon reaching a certain level, from it consuming a particular item, or from some other criterion being satisfied. 

## Graphic Design ##

Although there is no direct use for illustrations in the Tuxemon game, artworks are excellent for developing the creatures, promoting the game, and serving as references during spriting. 

There is a distinctive style, the "Sugimori style", that Tuxemon is sometimes faithful to. 

There are many tutorials for this style. My preferred one is:

* [NachtBeirmann's](http://nachtbeirmann.deviantart.com/art/Ken-Sugimori-Tutorial-Pt-1-420735324)

Also useful are:

* [Phatmon's](http://phatmon.deviantart.com/art/Phatmon66-s-Tutorial-on-Ken-Sugimori-style-art-436043210)
* [JelloJolteon2000's](http://jellojolteon2000.deviantart.com/art/A-GIMP-Sugimori-Walkthrough-256907607)
* [imp709's video tutorial](https://www.youtube.com/watch?v=8O13LCI192I)
* [jesgrad07's](http://jesgrad07.deviantart.com/art/Fakemon-Tutorial-138143305)
* [oripoke's](https://oripoke.wordpress.com/2014/12/05/fakemon-designs-masking-dramsama/)

### Software ###
I use Krita, but others work in GIMP, Photoshop or other drawing software.

## Sprites ##
With enough time and practice, anyone can make sprites. There are many free and open source tools available that you can use for creating sprites. Your first attempts at spriting may be met with criticism, but this criticism should be viewed constructively to help make your sprites better. Ignore the people who say "it's garbage" and take the advice of the others where you can. No one can sprite perfectly at first. 

Sprites should ideally be done using the Tuxemon Default Palette ([download it as a GPL file](http://www.tuxemon.org/files/Tuxemon.gpl)).

Alternatively, artwork colors can be converted to fit the Tuxemon palette by using the [PySNESify](https://github.com/ShadowApex/pysnesify) utility, which will change each pixel color to its closest color available from the SNES/GBA era platforms.

![](https://camo.githubusercontent.com/ade59ce282fc46512b80e3a26980c095cd13d6e1/68747470733a2f2f692e696d6775722e636f6d2f36436b4e5243392e706e67)

Sprites should be saved as PNG files. Do not save them as JPG files: they will lose quality. The PNG format is a lossless image format that will make sure that your images do not degrade in quality when you save them.

### Software

I recommend [Aseprite](http://www.aseprite.org/), but any painting program can be used. 

### Battle Sprites (Front and Back Sprites) ###
Front and back sprites are 64 by 64 pixels.

**Light Source:** Upper left corner.

**Angle:** The tuxemon should be facing the viewer, but at an angle so the left side of its body is also partly visible. 

**Techniques:** [Sel-out](http://www.yarrninja.com/pixeltutorial/chapter12.htm), Minimal Dithering, No Anti-Aliasing

**Colour Palette:** 16 colours selected from the palette, including white, almost-black and transparency.
 
#### Sizes ####
Although the total canvas is 64 by 64 pixels, only the largest tuxemon should fill up the entire space. 

The smallest creatures should occupy about 40 by 40 pixels, with small-to-medium creatures occupying 48 by 48 and medium-to-large ones 56 by 56.

![](http://tuxemon.referata.com/w/images/sizes.png)

The back sprite should fill about about the same amount of the canvas as the front sprite does. Generally, the back sprite is of the head and shoulders.

The only edge that should be cut off is the bottom. For example, this sprite is incorrect because the left-hand-side is cut off:

![](http://tuxemon.referata.com/w/images/Nemo01-back.png)

#### Great sprites
Many great sprites have been submitted for Tuxemon. Here are some examples:

![](http://tuxemon.referata.com/w/images/dune-pincher-front.png)
Dune Pincher by tamashihoshi.Notice how tamashihoshi didn't make the legs by copying one leg and using it multiple times. This should almost always be avoided, even for very small parts of the creature like eyes. In general, you should redraw each element. 

![](http://tuxemon.referata.com/w/images/anu_front.png)
Anu is very well put together by princess-phoenix. Because it's only a medium-sized creature, it doesn't take up the whole 64 by 64 pixels, only part of it. princess-phoenix has also made some parts more detailed and other parts less detailed: for example, the legs just end in points but the face is very complex. This suits the cartoony style of Tuxemon. 

![](http://tuxemon.referata.com/w/images/Hoarse-front.png)
rsg167's Hoarse is dynamic and interesting. 

![](http://tuxemon.referata.com/w/images/sumobug_front.png)
tamashihoshi's Sumobug is cute, well-proportioned and takes a concept - a sumo wrestler insect - to its natural conclusion.

![](http://tuxemon.referata.com/w/images/dracune.png)
Spalding004's Dracune is the cocoon of a blood-sucking butterfly, so of course it looks like a vampire hanging upside with its cloak wrapped around it! A very clever design. 

![](http://tuxemon.referata.com/w/images/wooden-donkey-front-alt.png)
Leo's unnamed wooden donkey looks adorable, and has a lovely mix of colours. The leaf hat is a nice touch!


#### Tutorials
My preferred tutorial is:

* [The-Godlings-Rapture](http://the-godlings-rapture.deviantart.com/art/Spriting-Fakemon-Tutorial-V-3-280927794)

Other good ones include:

* [blazeknight-94's](http://blazeknight-94.deviantart.com/art/Fakemon-Tutorial-283276446)
* [Dragonfly Cave includes good basic skills on outlines, shading, etc.](http://www.dragonflycave.com/recoloring.aspx)
* [Chesu's spriting series](http://www.pokecommunity.com/showthread.php?t=176686)
* [SirAquakip's](http://siraquakip.deviantart.com/art/Spriting-Tutorial-SirAquakip-401222417?q=favby%3Athefirebreather%2F12505205&qo=23)

### Face Sprites ###

Face sprites are two frames of an animation, saved as two separate 24 by 24 pixel PNG files. 

The face should fill most of the canvas, regardless of the size of the tuxemon. 

The faces are animated, but it is okay for them to move by only a pixel or two. For example, to represent bobbing just move the image in the second sprite up by one pixel. 

Generally, sel-out is not necessary for an image this size. A uniform almost-black outline is fine. 

The light source, if one exists, should be by the top-left.

Typically, the face is drawn as if the creature were facing directly ahead, but the same angle that is used in the sprites (facing the left of the viewer) is also acceptable. 

#### Examples
![](http://tuxemon.referata.com/w/images/sumoworm_face_1.png) ![](http://tuxemon.referata.com/w/images/sumoworm_face_2.png)

tamashihoshi's face sprites for the unnamed prevolution of Sumobug is my favourite. It is an iconic face, with an obvious but appealing motion (the chomping of the mandibles) and the shading is really nice. 

![](http://tuxemon.referata.com/w/images/dandicub_face.png) ![](http://tuxemon.referata.com/w/images/dandicub_face_2.png)

Face sprites don't have to be elaborate. Here, the animation is just moving one pixel up and then one pixel down, to reflect the bobbing motion of the floating Dandicub. 

## Rules ##

A tuxemon's stats and other in-game rules are defined in a JSON text file in the game's `resources/db/monster` folder. 

Tuxemon have a number of stats:

* Type(s)	
* ID	
* Weight	
* Attack*
* Defense*
* HP*
* Special Attack Base*
* Special Defense*
* Speed*
* XP Give Modifier	
* XP Require Modifier

\* These stats also have a range of stat modifiers, to reflect how the stat changes as the creature levels ups. 

We haven't set particular rules for stats yet. Just assign what you believe makes sense.

### Techniques

We haven't set particular rules for techniques yet. Just assign what you believe makes sense. 

## Other Details
At the moment, we do not describe or create cries, body shapes, egg groups, etc., for tuxemon. 

On the wiki we do record a tuxemon's "species name" - a word or two that describes an aspect of their nature. It is used in the format: "The X Tuxemon", like "The Flame Tuxemon" or "The Dark Forest Tuxemon". 

It's okay for multiple tuxemon - even unrelated tuxemon - to have the same species name.

## Distribution

When you've created your tuxemon (or part of it), you should:

* Upload any sprites and illustrations to the wiki 
* Post about it on a new thread in the forums

You might also want to post it on [r/fakemon](https://www.reddit.com/r/fakemon) or on DeviantArt. When I do this, I include a little link back to the project so we can promote Tuxemon. 
 
### Directly adding them to the Tuxemon game
Upload the creature's JSON file to the `resources/db/monster` folder and the creature's four PNG sprites (two face sprites, front sprite, back sprite) to the `resources/gfx/sprites/battle` folder.
 
To test out your new creature in Tuxemon, you'll need to use the [Tiled map editor](http://www.mapeditor.org) to edit one of the existing maps in `resources/maps` and add an **event action** to add your new creature to your party! For more information on adding event actions and conditions to a map, check out the [Quests/Events](map-editor-events) page.

![get-monster](http://www.tuxemon.org/images/wiki/tutorial/action_example.png)

Now when you launch Tuxemon, get your newly created monster and enter combat to see them in action!