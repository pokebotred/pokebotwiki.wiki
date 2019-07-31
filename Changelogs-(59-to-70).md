## Patch 63 (7/31/2019)

This patch does not have any new features or any particular updates. It's a hot fixing update that just fixes bugs and critical issues.

### • Fixed a critical security bug with merge - merging is now back for users.

Backups are now done for merging properly too which means a merge can be reverted at anytime that an error happens during the merge etc.

### • Fixed some bugs related to battle.

## Patch 62 (7/29/2019)

### • 14 new skins for Pokémons has been added.

Check this for more info:

### • Fixed some critical bugs

### • !stats now displays the total stats properly

### • !stats will now display combat mode (Whether the Pokémon is Neutral, Offensive or Defensive.)

### • !showteams now displays EXP for each pokémon.

### • !clearteam will clear the current team

## Patch 61 (7/29/2019)

### • Poké Points now have some usage.

See this for more information:

https://github.com/pokebotred/pokebotwiki/wiki/Pok%C3%A9-Points

### • Fixed a typo of "Moon Stone" that made it impossible to evolve Eevee into Umbreon.

### • Fixed TM prices.

### • New avatars and skins for pokémons has been added. Each with some additional minor abilities too.

### • Top players (Rank 1 - 10) are now rewarded Poké Points

### • Poké Points are rewarded with !freegift

### • Fixed some bugs.

## Patch 60 (7/28/2019)

### • !avatar is no longer case-sensitive.

## Patch 59 (7/28/2019)

### • Player avatars has been implemented

Please see https://github.com/pokebotred/pokebotwiki/wiki/Player-Avatars for more information.

Commands associated with avatars:

* !avatar NAME (Sets the avatar)
* !myavatars (Shows all your avatars)

### • !info No longer shows teams

### • !showteams will show your current teams. It works just like !info did with a filter for team index too.

```
!showteams
!showteams 2
```

### • New level filter for !pokemons etc.

You can now specify one of the following filters to filter by level.

* level= (Equal to the given level)
* level< (Below the given level)
* level<= (Below or equal to the given level)
* level> (Above the given level)
* level>= (Above or equal to the given level)
* level (This is the same as level>=)

Example:

```
!pokemons level<= 10 (Shows all pokémons that are below or equal to level 10)
!pokemons level= 50 (Shows all pokémons that are level 50)
```

### • Pokémon stats now show the value with their stats boosts included (Instead of separated as before.)

### • Fixed some bugs