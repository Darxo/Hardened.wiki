## Core Changes to Dynamic Spawns

- The decision whether to Upgrade an existing Unit or Spawn a new Unit is now deterministically handled by **IdealSize**
- If a UnitBlock has at least 1 unit spawned, then only the lowest currently __existing__ tier of that block is allowed to spawn
  - This naturally prevents single very low tier units from randomly appearing in lategame parties

### Idealsize

Whenever a party is being generated using a spawnlist, first its IdealSize is being determined.
- This party will not upgrade units until it hit the IdealSize
- This party will not spawn units, once it hits IdealSize, unless there is nothing to upgrade

Idealsize is roughly generated the following way
> - Base Value is 12
> - The average out of that value and the number of fieldable brothers is taken
> - That is multiplied by a `PartyMult`, which is provided by the Spawnlist and reflects the faction (many weak units/few strong units) and type (location, scout, caravan, ...) of that party
> - A random value between 75% and 125% of that is taken 2 times, and the value closer to 100% is chosen
> - Finally, if this value is smaller than 6 or larger than 24, then the average between it and the closest threshold is taken (compressed)
```