# Contents

* [UI](#UI)
* [Puzzle](#Puzzle)
* [Gameplay](#Gameplay)
* [Design](#Design)
* [Bugs](#Known-Bugs)

***

## UI
- [X] Make the Inventory system
  - [X] Have each Item go to the canvas
  - [X] Script the canvas
  - ~~[ ] Allow inventory reworking~~
  - ~~[ ] Allow the use of items on other inventory items to get new items~~
- [ ] Create a working settings screen
  - [ ] Add a walkthrough link
  - [ ] Add a timed mode, and **make sure IT IS DOABLE**
- [ ] Allow for buttons to start and stop the game.

***

## Puzzle

- [X] Make the puzzle prefab(?) & script
- [X] Make the "lock" script for the doors? (Or change a script so that unlocking an attached item unlocks the door).
- [X] Make some sort of feedback to show when you have the puzzle correct.
- [ ] Create some sort of hint for the final puzzle (NOTE: It is probably best that puzzle gets moved to the **END OF THE COURAGE ROUTE** in the final game).

***

## Gameplay 
(SEE THE LAYOUT DOCUMENT)
- [X] Finish Wall *Courage*
  - [X] Add the furniture
  - [X] Add the Door
    - [X] Add the Door's lock
  - [X] Add the puzzles 
- [X] Finish Wall *Fear*
  - [X] Add the furniture
    - [X] Add the Window's lock
  - [X] Add the puzzles
  - [X] Add the Door
- [X] Finish Wall *Bed*
 - [X] Add the Furniture
 - [X] Add the puzzles
- [X] Finish Wall *Closet*

- [X] Implement Portrait puzzle
- [X] Make Camera zoom ins

***

## Design
- [X] DRAW EVERYTHING
  - [X] Draw 16 lever icons
  - [X] Draw 10 number icons (Puzzle buttons)
  - [X] Draw 16-25 sprites for the poster puzzle (really the majority of this one is exporting them all).
    - [X] Draw However many more "special numbers" for the tree and gem puzzle
  - [X] ~~Draw the costume for the last puzzle. (Removing the collectible wire).~~ **Replaced with 3d shoes**
  - [X] Draw 4 or five posters and their push-pins.
  - [X] Draw the arrow buttons

  - [X] Draw the item sprites
    - [X] Draw the crowbar
    - [X] Draw the Letter
    - [X] Draw the Wire Cutters

***

## Known Bugs
- [?] Courage ending only says "Ending: " (Yes that space at the end is on purpose. My current guess is that the build's GUI is acting weird.)
- [X] Final puzzle does not show if the player has won or not. :(
  - However, the puzzle does work as intended.

- [X] Exit button does not remove player from the game... it only _freezes the game._ The player has to refresh to truly restart the game.
- [X] Certain items have janky hitboxes (the tutorial boxes, the necklace, etc.)

- [X] Courage Door still accepts a key to leave it.
- [X] Because the selected item is dealt with via tags, and the tags never reset careful players can unlock both endings in one playthrough.

- [ ] Lighting!!
  - [ ] The lighting is back to normal :[
  - [X] Tutorial lighting is all weird now. Need to deactivate them properly.