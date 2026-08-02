# General

## How exactly is Hardened harder than Reforged?
- The majority of perks are nerfed
- Enemy Ranged AI is fixed and actually aims for the best target
- Enemy AI is improved in many minor ways
- No more veteran perks
- Many cheese tactics are removed
- Destructable Shields hurt players more than enemies
- Tryout is twice as expensive
- Loot progression from enemies is slowed down (good shields/weapons come later + no attachements)
- No more free dagger swap makes daggering more risky
- Allies cause Crowded
- Expert Combat difficulty has 120% resources (up from 115%). Expert Economic Difficulty reduces Contract pay by -20% (down from -10%)
- Twice as much medicine is used to treat injuries
- World parties no longer show exact party size. Locations no longer show content at night
- Lowest Tier Camps are slightly stronger

## What purpose do those seemingly unbeatable high-tier locations serve?

- Generating high-level roaming parties
- World Building, by giving the player the feeling of them just being a small fish in this world
- Challenging content for 
  - people on easier difficulties
  - people who "finished the game"
  - people who specialized against this one faction
  - the odd person who is "well above the curve"

## Would be possible to have a standalone mod containing just Feature X from Hardened?

- Probably Not.
- Standalone mods create additional maintenance workload, especially if they are expected to be compatible outside of the Reforged ecosystem
- Many Features in Hardened rely on other infrastructure or fixes that only exists in Hardened. Splitting them up would mean to duplicate that code too

# Combat

## How does Hardened deal with "Chain Routing"?
Reforged addresses the morale check from deaths (chain routing) the following ways:
- When an ally starts fleeing, and you get morale checked, you gain +1 Resolve for each ally on the battlefield, during that check

Hardened disables that Reforged mechanic and employs these changes to combat chain routing (among other things)
- You can only receive 1 negative morale check per turn from allies going fleeing
- You only receive negative morale checks from fleeing allies if you can see them
- Negative morale no longer reduces Resolve

## How does the downside of the perk Parry interact with its upside?
- The **Melee Defense** bonus scales off of a __Base__ **Ranged Defense**, and is therefore unaffected by any modifiers to that Attribute, including this perk's own penalty
- You can check your **Base Ranged Defense** when hovering over that attributes bar in your character screen