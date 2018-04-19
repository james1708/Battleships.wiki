# Issues Found

## Code
* No case option available for selecting easy difficulty within StartGame method
* A lot of sections of code have been commented out and are no longer functional to the project, whether this is intentionally done to improve the functionality of the project or to hinder it is unknown

## Commented out sections
* DeploymentController.vb, 118-119
* DeploymentController.vb, 122-123
* DeploymentController.vb, 133-135
* DeploymentController.vb, 138-139
* DeploymentController.vb, 146-147

* GameResources.vb, 185
* GameResources.vb, 192

* MenuController.vb, 117
* MenuController.vb, 127
* MenuController.vb, 140
* MenuController.vb, 175

* UtilityFunctions.vb, 101
* UtilityFunctions.vb, 121

## Game
### Board Setup Screen
* Mouse X position does not match screen selection.
* Ship rotate button shuffles all the positions of the ships
* No ability to accurately place ships in desired position
* Inconsistent starting of the game button

### Gameplay
* Text when player hit says "AI destroyed enemy X"
* Once a ship has been hit both player and AI get another shot until the ship is destroyed
* Once AI has hit a ship it will never miss a shot until the ship has been sunken while playing on hard

### High Scores
* High scores don't save
* High scores only allow 2 characters

## Issues Resolved
* No easy bot difficulty
* high scores don't save
* High scores only allow 2 characters
* Ship rotate button shuffles all the positions of the ships (fixed in mouse button mapping)
* no ability to accurately place ships in desired position (fixed in mouse button mapping)
* inconsistent starting of game button (fix in mouse button mapping)
* surrender button doesn't take you anywhere

# Improvements
* Addition of a mute button for the music
* Change the hit and miss markers to something more appealing
* Add a key to the player and opponents target grid
* Add labels to the deployment buttons