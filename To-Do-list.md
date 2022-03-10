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
- [ ] Allow for buttons to start and stop the game.

***

## Puzzle

- [X] Make the puzzle prefab(?) & script
- [X] make the "lock" script for the doors? (Or change a script so that unlocking an attached item unlocks the door).
- [X] Make some sort of feedback to show when you have the puzzle correct.

***

## Gameplay 
(SEE THE LAYOUT DOCUMENT)
- [X] Finish Wall *Courage*
  - [X] add the furniture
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
    - [X] draw the Letter
    - [X] Draw the Wire Cutters

***

## Known Bugs
- [ ] Courage ending only says "Ending: " (Yes that space at the end is on purpose. My current guess is that the build's GUI is acting weird.)
- [X] Final puzzle does not show if the player has won or not. :(
  - however, the puzzle does work as intended.

- [ ] Exit button does not remove player from the game... it only _freezes the game._ The player has to refresh to truly restart the game.
- [X] Certain items have janky hitboxes (the tutorial boxes, the necklace, etc.)

- [ ] Lighting!!
  - [ ] the lighting is back to normal :[
  - [X] tutorial lighting is all weird now. Need to deactivate them properly.