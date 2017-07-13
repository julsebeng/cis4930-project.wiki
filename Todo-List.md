* Todo 7/10/17
    * Life bar
    * ~~Living entity superclass~~
    * Player attacks
    * Items

## Mechanics
* Menus
    * ~~Start~~
    * ~~Pause~~
* Character movement
    * ~~Basic movement~~
    * ~~More nuanced movement (momentum, resolving multiple buttons pressed at once, etc)~~
    * ~~Collision~~
* Room transitions
    * Collision detection with edge of screen/"doorway"
* Enemy movement
* Item behavior (good, bad)
* Random Floor generation
    * there will be a couple special room types: floor_start and boss, maybe others. The following applies to all other generic room types
    * every room defaults to being fully closed in
    * A floor has some equation to determine its size (FM = floor multiplier)
        * size/room count = 2*FM +\- rand(0,FM) -- as an arbitrary example
    * when generating a room create a probability that that room will lead to another room at one of the three exit possibilities (top/right/bottom/left; one will have been the entrance) and if it is decided that location is an exit then remove the wall at that location
        * the probability is based on how many rooms have been generated so far versus how many rooms the floor was calculated to have
* Random item generation
    * At points in the game when the player is given an item (after beating boss) generate a random index to draw from a list of items. Remove the item from the list after
* Random enemy generation
    * perhaps enemies won't be random but will be placed manually into rooms going with manual room design

## Assets
* Main character
* Enemy sprites
* Item drop sprites

## Design Elements
* Items
    * Weapons/shields
    * Armor
    * Charms
* Enemies
* Rooms
    * floors/themes
* Bosses
* Objectives