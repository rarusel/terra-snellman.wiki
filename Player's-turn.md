# Full turn 

Here is what happens when it's the logged in player's full turn: 

* In `game.js`, the function `draw` is called (from where?). 
* `draw` calls `drawActionRequired`. 
* `drawActionRequired` goes through the entries in `state.action_required` and 
outputs `span`s with information about which player should take which action. 
For factions `f` who should take a power leeching decision, `state.factions[f].can_leech` is set to true.
If you're logged in as one of the game's players, it outputs the data entry tabs. 
Upon clicking on the "Move" button, `updateMovePicker` is called. 
* For a full turn, `updateMovePicker` calls the specific `addXToMovePicker` functions, which I will go through now individually. 

## Pass
* In `game.js`, `addPassToMovePicker` takes care of making the action Pass actionable. 
The button labeled "Pass" is created, together with the text and the drop-down menu to its right. 
* In our appendix of `game.js`, we add the following: 
  * For all bonus tiles in the pool, and for the bonus tile in the current player's inventory, we call our redefinition of `markActionAsPossible`, which gives them a green highlight and displays a context menu when you click them. 
  * For bonus tiles in the pool, the context menu displays a button which previews the command `pass bonX`. 
  * For the bonus tile in the player's inventory, in rounds 1-5, the context menu displays images of the available bonus tiles together with buttons that preview the commands `pass bonX`. 
  * For the bonus tile in the player's inventory, in round 6, the context menu displays a button that previews the command `pass`. 

# Non-blocking intermediate turns 

Leech 

# Blocking intermediate turns 

Decide on cult income 