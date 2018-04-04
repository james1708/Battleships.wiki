# Issues Found

## Code
* No case option available for selecting easy difficulty within StartGame method
* A lot of sections of code have been commented out and are no longer functional to the project, whether this is intentionally done to improve the functionality of the project or to hinder it is unknown
* * DeploymentController.vb, 118
## Game
### Board Setup Screen
* Mouse X position does not match screen selection.
* Ship rotate button shuffles all the positions of the ships
* No ability to accurately place ships in desired position
* Cannot start game while middle ship is selected

### Gameplay
* Text when player hit says "AI destroyed enemy X"
* Once a ship has been hit both player and AI get another shot until the ship is destroyed
* Once AI has hit a ship it will never miss a shot until the ship has been sunken

### High Scores
* High scores don't save
* High scores only allow 2 characters

## Issues Resolved