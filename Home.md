**Welcome to my Bounty Hunter Game Wiki!**

My Bounty Hunter game aims to immerse the player in the wild wild west and what its like to be a Deputy Sheriff on duty in a new town trying to figure out which member of the community has gone violent! This can be achieved by interacting with each of the towns folk. Listen to each of there stories very closely to figure out who did it. Each story will point you in the direction of a clue. Collecting all of these clues will grant you the victory you're looking for.

## **Story and Level Design**

The story is very straight forward. A small community moved across the Mississippi River to their newly built town, eager to live a happy new life. Unfortunately one member goes rogue and attacks Saloon Sally in the middle of the night. The entire level is the new town they have moved into with the main building being the Saloon. The towns folk are spread out around the town center to encourage the player to explore the entire town.

## **Controls**
* Player Movement controlled with - WASD
* Talk - F
* Pause Menu - Escape

## **Initial Planning and Sketches**
https://imgur.com/a/rAqlDuA

## **Play-testing**

A play-testing session was held by myself with some of my peers to see how I could improve the game. Important notes which came from this were;
* Bug fixes - A bug where the player would fall through the floor in certain areas of the level (fixed with improved collision detection with a ground check on the player). A bug where some NPCs would repeat other NPCs dialogue (fixed by clearing dialogue on DialogueNextSentence function). A bug where the player couldn't pick up one of the clues (This happened due to the collision detection not occurring due to poor placement of the clue near other objects which obstructed their collider). A bug where NPCs would fall half way through the ground when animating (fixed by changing the animation rig to Humanoid and baking poses).
* Add more satisfying end. The initial ending to the game was a static victory screen. A new dynamic victory experience was added.
* It was difficult to know what was a clue or not a clue. (Addressed by adding a clue UI element and a highlighted blue outline to clue items)
* The NPCs do not add to the atmosphere. (Addressed by giving each NPC a unique animation)
* "I got lost and didn't really know what I was investigating. (Addressed by adding a dynamic home screen which sets the tone for the game and the injured Sheriff character to give orders to the player as their first interaction).
* Some good feedback included the minimalistic user interface which allowed players to be more immersed. The sound track being a good choice and the overall western setting to be enjoyable.

## **Itch.io**
https://thomaskflynn.itch.io/bounty-hunter


## **References**
1. All 3D Level and NPC assets were purchased from the Unity store with a single entity license. (https://assetstore.unity.com/packages/3d/environments/historic/polygon-western-low-poly-3d-art-by-synty-112212?aid=1100l355n&gclid=Cj0KCQjwytOEBhD5ARIsANnRjVhEJjBtlcdEqXfw95pgaPZKM9jXLztDaOj8zyAVm2ilOb623Xd4l8IaAvlbEALw_wcB&pubref=UnityAssets%2ADynNew08%2A1723478829%2A67594162255%2A336277500151%2Ag%2A%2A%2Ab%2Ac%2Agclid%3DCj0KCQjwytOEBhD5ARIsANnRjVhEJjBtlcdEqXfw95pgaPZKM9jXLztDaOj8zyAVm2ilOb623Xd4l8IaAvlbEALw_wcB&utm_source=aff)

2. All Sound effects were collected from Envato Elements - https://elements.envato.com/