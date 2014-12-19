# Creating Tilesets
Tuxemon uses the [Tiled map editor](http://www.mapeditor.org) to create all of the maps seen in the game. With Tiled, you can load multiple tileset images which contain various tiles that can be used in your maps. A tileset image can be *any* size, as long as the individual tiles themselves are **16 x 16** pixels in size.

Here is an example of the size of a single tile in a tileset:

![Tile Size](http://placehold.it/16x16) ![Sign Sprite](http://tuxemon.org/images/wiki/gfx/sign.png)

Here is what a whole tileset image might look like:

![floorsandwalls](https://git.tuxemon.org:3000/uploads/tuxemon/tuxemon/5c84a9d02a/floorsandwalls.png)

# Using your tilesets in Tuxemon
You can use your tilesets in Tuxemon by simply placing your tileset images in `resources/gfx/tilesets` and then adding your tileset to a map using the [Tiled map editor](http://www.mapeditor.org). For more information on how to add your tileset to  map, take a look at the [Creating Maps](creating-maps) page.