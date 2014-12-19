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

Creatures in Tuxemon can have up to **two types**. Consider looking at the [creature types page](creature-types) for the current list of available types. If your creature doesn't fall into one of these types, you may want to propose a new type to be included in the game either on the [Tuxemon subreddit](http://www.reddit.com/r/tuxemon) or [emailing us](mailto:info@tuxemon.org) directly.

Once you have decided on the type(s) of your creature, consider what the creature might morph into, what [techniques](techniques) your creature might learn, and at what level it will learn them.

# Designing the sprites

---------------------------

Once you have an idea about your creature's [types](creature-types) and [techniques](techniques), you'll want to create the sprites that will be used in battle and menus. All creature sprites should conform to the size information specified on the [graphics sizes page](graphics-sizes). You can view a very good spriting tutorial [here](http://the-godlings-rapture.deviantart.com/art/Spriting-Fakemon-Tutorial-V-3-280927794) for pointers on creating monster sprites. Battle sprites should be **64 x 64** and menu sprites should be **24 x 24**:

Front Sprite: 64 x 64

![Front Sprite](http://placehold.it/64x64) ![Front Tuxemon Sprite](http://tuxemon.org/images/wiki/gfx/sprites/battle/bamboon-front.png)

Back Sprite: 64 x 64

![Back Sprite](http://placehold.it/64x64) ![Back Tuxemon Sprite](http://tuxemon.org/images/wiki/gfx/sprites/battle/bamboon-back.png)

 &nbsp;
 &nbsp;

Menu Sprite: 24 x 24

Menu sprites are two frames of animation in *separate* PNG files.

![Menu Sprite](http://placehold.it/24x24) ![Menu Tuxemon Sprite 1](http://tuxemon.org/images/wiki/gfx/sprites/battle/bulbatux-menu.gif) ![Menu Tuxemon Sprite 1](http://tuxemon.org/images/wiki/gfx/sprites/battle/bulbatux-menu01.png) ![Menu Tuxemon Sprite 2](http://tuxemon.org/images/wiki/gfx/sprites/battle/bulbatux-menu01.png)

All creature sprites should be PNG images placed under `resources/gfx/sprites/battle`.

# Adding your creature to the monsters database

-------------------------------

After creating your creature's sprites, you'll need to add your creature to the [monsters database](monster-table). This database contains all of the details of each monster available in the game. You can access this database by using a SQLite management utility (like [sqliteman](http://sourceforge.net/projects/sqliteman/)) and opening up the `resources/db/monster.db` database. Here you will specify your monster's name, and stats.

![Screenshot from 2014-08-28 18:19:05](https://git.tuxemon.org:3000/uploads/tuxemon/tuxemon/61997d0ead/Screenshot_from_2014-08-28_18_19_05.png)

After adding your monster's details to the [monster table](monster-table), you'll need to add your monster's sprite graphics locations in the [sprite table](sprite-table) in the `resources/db/monster.db` database. The **"monster_id"** should be the id of your monster that you created in the [monster table](monster-table).

![Screenshot from 2014-08-28 18:20:17](https://git.tuxemon.org:3000/uploads/tuxemon/tuxemon/0d479b4183/Screenshot_from_2014-08-28_18_20_17.png)


# Adding techniques to your monster

-------------------------------

Once you have added your creature to the monster database, now you can specify what techniques your monster will learn and at what level they will learn them at. To add the techniques your monster will learn, open up the same `resources/db/monster.db` database using a SQLite management utility and add entries to the [moveset table](moveset-table). The **"monster_id"** should be the same id that you used for your monster in the [monster table](monster-table). The **"technique_id"** should be the id of the technique you'd like your monster to learn from the [technique table](technique-table).

![Screenshot from 2014-08-28 18:21:58](https://git.tuxemon.org:3000/uploads/tuxemon/tuxemon/2eb2972862/Screenshot_from_2014-08-28_18_21_58.png)

# Using your creature in Tuxemon

----------------------------

To test out your new creature in Tuxemon, you'll need to use the [Tiled map editor](http://www.mapeditor.org) to edit one of the existing maps in `resources/maps` and add an **event action** to add your new creature to your party! For more information on adding event actions and conditions to a map, check out the [Quests/Events](map-editor-events) page.

![get-monster](https://git.tuxemon.org:3000/uploads/tuxemon/tuxemon/96dce8e334/get-monster.png)

Now when you launch Tuxemon, get your newly created monster and enter combat to see them in action!

