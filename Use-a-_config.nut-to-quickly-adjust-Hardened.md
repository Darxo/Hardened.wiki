## Overview

Hardened supports maintaining a standalone `_config.nut` script file in your `/data` folder.
This file can be used to quickly (requires restart) adjust many static values in the game, if you know those values.
It is an easy way to adjust the mod to your liking, and sharing those changes with other people, without having to create a full mod.

## General

- The complete filename must be `_config.nut`
- This file must sit in the `/data` folder from your battle brothers installation, where you also put all the other mods
- The scripting language used for writing such a _config is called [Squirrel](https://developer.electricimp.com/squirrel) and is the same language that Battle Brothers mods are made with
  - In order to quickly disable a line of code, write `//` in front of it; or remove that from it to enable the line
- This file is loaded only once, when you start your game. If you do changes then you need to restart your game for them to take effect
- If the config was created correctly and loaded, you will see the line `Hardened: _config.nut was found and will be loaded now` in your log.html

# Frequently Asked for Configurations

```
// Each Reputation point causes contracts to be this much more lucrative and dangerous
// ::Hardened.Global.ContractScalingPerReputation = 0.001;

// Contracts never scale beyond this value
// ::Hardened.Global.ContractScalingMax = 10.0;

// This world scaling is happening from day one. This scales multiplicatively with PerDay scaling
// ::Hardened.Global.WorldScalingBase = 1.0;

// Each passed day causes the world to be this much more dangerous
// ::Hardened.Global.WorldScalingPerDay = 0.013;	

// The world will never scale beyond this value
// ::Hardened.Global.WorldScalingMax = 5.0;
```