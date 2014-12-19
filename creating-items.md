**Contents**
* [Creating Items](#creating-items)
* [Creating Item Graphics](#creature-item-graphics)
* [Adding your item to the item database](#adding-your-item-to-the-item-database)
* [Using your item in Tuxemon](#using-your-item-in-tuxemon)

# Creating Items
When creating content, you might want to add your own cool item to the game. This page will walk you through creating your own item and discuss how you can use it in the game.

# Item Design
Items in Tuxemon can be created by adding an entry to the [item database](item-table). From there, you can specify the name of the item, its type, description, power, and [item effects](item-effects). An item's effects are the heart of what makes an item unique. You can have as many item effects bound to an item as you'd like to create an item with unique behavior. To create a **brand new** item effect, you'll need to add it as a new method to the [core.components.item.Item](http://www.tuxemon.org/docs/core.components.item.html#core.components.item.Item) class.

# Creating Item Graphics

Item sprites should be PNG images that are **24 x 24** pixels in size. Here is an example of some item sprites:

![Item Sprite](http://placehold.it/24x24) ![Potion Sprite](http://tuxemon.org/images/wiki/gfx/items/potion.png) ![Super Potion Sprite](http://tuxemon.org/images/wiki/gfx/items/super_potion.png)

After creating your item sprite, put your graphic under `resources/gfx/items`.

# Adding your item to the item database
After creating your item's graphic, you'll need to add your item to the [item database](item-table). This database contains all of the details of each item available in the game. You can access this database by using a SQLite management utility (like [sqliteman](http://sourceforge.net/projects/sqliteman/)) and opening up the `resources/db/item.db` database. Here you will specify your item's name, [effects](item-effects), type, and graphic.

Items can be created by adding a new entry to the [Item Database](item-table). With each new item, the following data must be entered:

* **id** - The id of the individual item.
* **name** - The name of the item.
* **effect** - A comma-separated list of [effects](item-effects) that will go off when this item is used. Multiple [effects](item-effects) can be bound to a single item.
* **type** - The type of item this is. Different things will happen depending on the type of an item. For example, if an item's type is "Consumable", it will be removed from the player's inventory upon use.
* **power** - Amount of power the item has. Used in "effect" calculations (such as healing).
* **description** - An in-game description of the item.
* **sprite** - The relative path to the sprite image associated with this item.

![Screenshot from 2014-08-27 18:35:02](https://git.tuxemon.org:3000/uploads/tuxemon/tuxemon/1d75a00420/Screenshot_from_2014-08-27_18_35_02.png)

# Using your item in Tuxemon
You can use add your item to the player's inventory by creating an *action event* with an action type of "add_item" using the [Tiled map editor](http://www.mapeditor.org). For more information on adding event actions and conditions to a map, check out the [Quests/Events](map-editor-events) page.
