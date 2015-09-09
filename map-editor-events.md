**Contents**
* [Introduction](#introduction)
* [Creating an event](#creating-an-event)
    * [Event Conditions](#event-conditions)
    * [Event Actions](#event-actions)
* [Examples](#example)
* [Event Reference](#event-reference)
    * [Condition Reference](#condition-reference)
    * [Action Reference](#action-reference)

# Introduction
Quests and dialog in-game are created through Tuxemon's event system. All events in the Tuxemon event system are stored as objects in each individual map file using a TMX map editor like the free and open source [Tiled map editor](http://www.mapeditor.org/). This way it is possible to quickly and easily add new events such as dialog, trainer battles, etc. to each map.

There are two components to an event: **conditions** and **actions**. A **condition** is a certain condition or set of conditions such as *"player at location"* that must be true in order to execute an action or group of actions. An **action** is an action such as *"display dialog"* or *"start battle"* that will be executed in the event that all of its conditions are true.

Try loading an existing map under `resources/maps` in [Tiled map editor](http://www.mapeditor.org/) and see how existing events are set up as an example. Looking at existing maps is a great way to get started.

# Creating an event
Events are defined in an **"Object Layer"**. Click on the **"Objects"** tab and click the ![](http://www.tuxemon.org/images/wiki/tutorial/tiled-new-obj.png) icon to create a new Object Layer and name it "Events".

![](http://www.tuxemon.org/images/wiki/tutorial/map-tutorial11.png)

## Event Conditions
You can create an event condition by adding an object with a type of "event" to an object layer using a TMX map editor like [Tiled](http://www.mapeditor.org/). After creating an event, add a custom property and name it "**cond1**". You can have any number of conditions tied to a single event.

Each condition property's values are formatted in the following way separated by spaces:

`<operator> <condition> <parameters>`

* **operator**: Whether or not this condition should be true. Can be either `is` or `not`.
* **condition**: The name of the condition to check for. Check the [Condition Reference](#condition-reference) for a list of available conditions.
* **parameters**: The condition's parameters such as tile position, etc.. Check the [Condition Reference](#condition-reference) for a list of available condition parameters.

Here are some example event conditions:

![Condition Example](http://www.tuxemon.org/images/wiki/tutorial/condition_example.png)


 &nbsp;
 &nbsp;
## Event Actions
Event actions can be defined within a map editor such as [Tiled](http://www.mapeditor.org/). After creating an event, add a custom property and name it "**act1**". You can have any number of actions tied to a single event.

Each action property's values are formatted in the following way separated by spaces:

`<action> <parameters>`

* **action**: The name of the action to check for. Check the [Action Reference](#action-reference) for a list of available actions.
* **parameters**: The action's parameters such as tile position, etc.. Check the [Action Reference](#action-reference) for a list of available action parameters.

Here are some example event actions:

![Action Example](http://www.tuxemon.org/images/wiki/tutorial/action_example.png)

# Example

Here is an example of how you would define an event using [Tiled](http://www.mapeditor.org/):  
![Event Example](http://www.tuxemon.org/images/wiki/tutorial/event_example.png)

# Event Reference

## Condition Reference

Here is a list of currently implemented conditions:

| type | parameters | description
|:-----------|:-----------|:-----------|
| true | None | This condition will always evaluate to *True* (unless the "is_not" operator is used)
| player_at | None | Check to see if the player is inside the condition's area. This includes condition areas that are greater than one tile in size. 
| player_facing | direction | Check to see if the player is facing: "up", "down", "left" or "right".
| player_moved | None | Checks to see if the player has just moved. If the player is standing still, this condition will return False.
| inventory_contains | item | Not yet implemented.
| combat_started | None | Check to see if combat has currently started.
| button_pressed | pygame_key | Check to see if a particular key has been pressed. E.g. "K_RETURN".
| variable_set | variable_name:value | Check to see if *variable_name* has been set to *value*.
| npc_exists | npc_name | Check to see if an NPC exists on the current map with *npc_name*.
| facing_npc | npc_name | Check to see if the player is facing an NPC with the name *npc_name*.
| party_size | check,party_size | Perform a check on the player's party size. The "check" parameter can be: "equals", "less_than", or "greater_than".
| music_playing | music_file | Check to see if the specified music file is currently playing.

## Action Reference

Here is a list of currently supported actions. New event actions can be created by creating a new function under the **core.components.event.Action** class:

| type | parameters | description
|:-----------|:-----------|:-----------|
| teleport | map_name,x,y | Teleports the player to a given position on a map.
| transition_teleport | map_name,x,y,transition_time | Teleports the player to a given position on a map with a screen transition over x seconds.
| set_variable | variable_name:value | Sets an arbitrary variable to a particular value.
| play_sound | filename | Plays an audio file located under "sounds/".
| play_music | filename | Plays an audio file located under "music/" on a loop.
| player_face | direction | Makes the player face a particular direction. Parameter can be set to: "left", "right", "up", or "down".
| pause_music | None | Pauses the currently playing music.
| fadeout_music | time_seconds | Fades out music over x seconds.
| dialog | text | Opens the dialog box with provided text.
| screen_transition | transition_time | Fades the screen to black over x seconds.
| create_npc | name,tile_pos_x,tile_pos_y,animations,behavior | Creates an NPC and places him on the current map.
| start_battle | npc_id  | Start a battle with an NPC defined in the npc.db database.
| add_monster | monster_name | Add the specified monster to the player's party.
| random_encounter | encounter_id | Randomly start a battle based on the encounter group looked up via the encounter_id. In most circumstances you will pair this action with the "player_at" and "player_moved" conditions.
| play_map_animation | animation_name,duration,loop,pos_x,pos_y | Plays an animation on the map. "pos_x,pos_y" can also be "player" if you want to draw the animation at the player's location. Loop can be either "loop" or "noloop".
