# Creating AIs
Tuxemon's combat AI is all handled in the [core.components.ai](http://www.tuxemon.org/docs/core.components.ai.html) Python module. When a battle starts the trainer or creature will be associated with an [AI](http://www.tuxemon.org/docs/core.components.ai.html#core.components.ai.AI) instance. 

At the beginning of each turn in combat, the AI will execute the "make_decision" method which passes the current player and current NPC dictionaries containing ALL of the party information. At the end of this method, the AI must return a "decision" tuple which contains what the AI wishes to do during this turn.

Here is an example of what a decision tuple might look like if the AI decided to use their monster's *first* technique:

```python
return technique_to_use, target_monster
```

The decision tuple can contain one of the following "technique" object types:

* ```'technique'``` -- Use the current monster's technique
* ```'item'``` -- Use an item the NPC has in their inventory
* ```'monster'``` -- Switch monsters
* ```'run'``` -- Run away from combat