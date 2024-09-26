Welcome to the Brain Dungeon wiki!

**Time pressure**
*Certain amount per room
*Time is dependent on number of doors (eg, 2 doors is 2s, 5 doors is 5s)

**Player Movement**
* Thumbstick will allow multiple doors per wall
* Could tap the door

**Door States**
* Blocked (Cannot attempt to go through)
* Cursed (Substates: Hidden, Revealed)
* Open (Substates: Hidden, Revealed, Unmarked)

**Room Layout**
* Square
* 3 doors per wall (all start blocked)

**Room Generation
1. Put return door in (include link back to prev room, include a direction animation)
2. decide if it's the end room, if so put no more doors in
3. If not, put 1 exit door in (don't build it yet)
4. Decide if there is a bonus room (unmarked) and put it in (build it. bonus rooms only have 1 entrance/exit, they may contain Incense, Wards, Compass or be Empty)
5. Go through all remaining doors and decide if they are cursed or blocked
6. Build the next room

**Dungeon Generation**
*Proc Gen
*Probabilities for elements based on level (eg extra doors)
*Can only see one room at a time

**Player Inventory**
* Num Wards (Wards automatically used to block curses, and are expended when used)
* Num Incense (Incense is a consumable which reveals at least one cursed door, expended on use, probability based)
* Num Compass (Compass is a consumable which reveals which door is the right door, expended when used)

*Game States*
Chase
* Stars with "Follow that Gremlin!"
* When in the room, gremlin goes straight to the door, he is impossible to catch (has a headstart and is faster than the player)
* Gremlin always takes the same time to go to the door, regardless of distance
* When gremlin goes into the next door, still count time, when entering the next room, start him that percentage along his movement
* If gremlin ever get to 100% in the next room before player enters, the gremlin is considered lost and the player has to guess their way
* Once the gremlin reaches the last room, they go to the center, dissapear in a puff of smoke and drop the key
* The player can go into any room they like during the chase

Return
