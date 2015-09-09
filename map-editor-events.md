**Contents**
* [Introduction](#introduction)
* [Creating an event](#creating-an-event)
    * [Event Conditions](#event-conditions)
    * [Event Actions](#event-actions)
* [Examples](#example)
* [Event Reference](#event-reference)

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

* **action**: The name of the action to execute. Check the [Action Reference](#action-reference) for a list of available actions.
* **parameters**: The action's parameters such as tile position, etc.. Check the [Action Reference](#action-reference) for a list of available action parameters.

Here are some example event actions:

![Action Example](http://www.tuxemon.org/images/wiki/tutorial/action_example.png)

# Example

Here is an example of how you would define an event using [Tiled](http://www.mapeditor.org/):  
![Event Example](http://www.tuxemon.org/images/wiki/tutorial/event_example.png)

# Event Reference

For a list of all available actions and conditions in Tuxemon, check out the [Event Reference](event-reference) page.