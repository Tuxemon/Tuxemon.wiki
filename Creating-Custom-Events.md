# Introduction
The Tuxemon event system is designed to easily allow users to create new actions and conditions that you can use in-game. This page will show you how to create your own "Hello World" action, but first, a brief explanation about *how* the event system works.

The Tuxemon event engine begins by first loading all of the events defined in the currently loaded map. After all the map's events have been loaded, the event engine will, *every frame*, loop through each event and check to see if all the conditions for that event are `True`. If each condition returns `True`, it will execute all of the actions defined in that event in order (e.g. `act1`, `act2`, etc.).

![Event Engine Diagram](http://i.imgur.com/6LvZrBv.png)


# Creating conditions

# Creating actions