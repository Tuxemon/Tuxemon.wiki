**Contents**
* [Creating Creatures](#creating-creatures)
* [Creature Design](#creature-design)
* [Designing the sprites](#designing-the-sprites)
* [Adding your creature to the monsters database](#adding-your-creature-to-the-monsters-database)
* [Adding techniques to your monster](#adding-techniques-to-your-monster)
* [Using your creature in Tuxemon](#using-your-creature-in-tuxemon)

# Creating Creatures

When creating content, you might want to create a cool new creature. This page will walk you through the creation of a new creature and discuss how you can use it in-game. 

# Creature Design

--------------------

Before creating your creature, consider reading the [Tuxemon Design Guide](Design-Guide) for more information on the style your monster should have.

Creatures in Tuxemon can have up to **two types**. Consider looking at the [creature types page](creature-types) for the current list of available types. If your creature doesn't fall into one of these types, you may want to propose a new type to be included in the game on the [Tuxemon Ideas Forum](http://forum.tuxemon.org/viewforum.php?id=9), the [Tuxemon subreddit](http://www.reddit.com/r/tuxemon), or [emailing us](mailto:info@tuxemon.org) directly.

Once you have decided on the type(s) of your creature, consider what the creature might morph into, what [techniques](techniques) your creature might learn, and at what level it will learn them.

# Designing the sprites

---------------------------

Once you have an idea about your creature's [types](creature-types) and [techniques](techniques), you'll want to create the sprites that will be used in battle and menus. All creature sprites should conform to the size information specified on the [graphics sizes page](graphics-sizes). You can view a very good spriting tutorial [here](http://the-godlings-rapture.deviantart.com/art/Spriting-Fakemon-Tutorial-V-3-280927794) for pointers on creating monster sprites. Battle sprites should be **64 x 64** and menu sprites should be **24 x 24**:

Front Sprite: 64 x 64

![Front Sprite](http://placehold.it/64x64) ![Front Tuxemon Sprite](https://raw.githubusercontent.com/Tuxemon/Tuxemon/master/tuxemon/resources/gfx/sprites/battle/bigfin-front.png)

Back Sprite: 64 x 64

![Back Sprite](http://placehold.it/64x64) ![Back Tuxemon Sprite](https://raw.githubusercontent.com/Tuxemon/Tuxemon/master/tuxemon/resources/gfx/sprites/battle/bigfin-back.png)


Menu Sprite: 24 x 24

Menu sprites are two frames of animation in *separate* PNG files.

![Menu Sprite](http://placehold.it/24x24) ![Tuxemon Menu Sprite](https://raw.githubusercontent.com/Tuxemon/Tuxemon/master/tuxemon/resources/gfx/sprites/battle/bigfin-menu01.png) ![Tuxemon Menu Sprite](https://raw.githubusercontent.com/Tuxemon/Tuxemon/master/tuxemon/resources/gfx/sprites/battle/bigfin-menu02.png) ![Tuxemon Menu Sprite](http://i.imgur.com/IGxf46S.gif)

All creature sprites should be PNG images placed under `resources/gfx/sprites/battle`.

# Adding your creature to the monsters database

-------------------------------

After creating your creature's sprites, you'll need to add your creature's details to the [monsters directory](monster-data). You can do this by creating a simple text file under `resources/db/monster` that ends in ".json". Monsters' details are defined in [JSON format](http://en.wikipedia.org/wiki/JSON) and contain everything about the monster, including stats, name, descriptions, techniques they learn, etc. The simplest way to do this is to copy an existing monster file and edit it to your liking.


# Using your creature in Tuxemon

----------------------------

To test out your new creature in Tuxemon, you'll need to use the [Tiled map editor](http://www.mapeditor.org) to edit one of the existing maps in `resources/maps` and add an **event action** to add your new creature to your party! For more information on adding event actions and conditions to a map, check out the [Quests/Events](map-editor-events) page.

![get-monster](http://www.tuxemon.org/images/wiki/tutorial/action_example.png)

Now when you launch Tuxemon, get your newly created monster and enter combat to see them in action!

