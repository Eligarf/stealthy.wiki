### Spot details
- Stealthy's default Spot effect has a one turn/six second duration. This isn't from RAW, but is an approximation I've chosen that seems to work well in my games.
  - This may be renamed to 'Searching' in the future, GMs are free to rename it now.
- The initial stored Perception value from the roll uses passive Perception as a floor. An option is available in the settings to override this.

### Stealth vs Perception Ties
D&D 5E treats skill contest ties as preserving the status quo, so use of passive value for either skill makes a claim of owning the status quo and thus winning ties. If Perception and Stealth are both passive, I assume Stealth takes the active role of wanting to change the status quo from visible to hidden. An active Perception check is only necessary if the passive Perception was beaten by Stealth, so in this case Hidden is now the status quo condition and Stealth wins ties with the active result. More simply, **ties are won by passive Perception and lost by active Perception.**

### Vision-5e
If this module is detected, Stealthy will hook to the detection modes that stealth can reasonably affect:
* `basicSight`
* `devilsSight`
* `etherealSight`
* `hearing`
* `lightPerception`
* `seeAll`
* `seeInvisibility`
* `witchSight`

### Lighting effects
See [[Token Lighting|Token Lighting]]

### Umbral Sight is deprecated
Use the vision5e module for this