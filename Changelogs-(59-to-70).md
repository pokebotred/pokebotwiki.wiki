## Patch 70 (8/10/2019)

### • Quests has been added.

For more information see:

https://github.com/pokebotred/pokebotwiki/wiki/Quests

### • Pokémon Stats for User Pokémons has been migrated and updated to fix stat bugs.

### • Missing baby statuses for pokémons has been fixed.

### • New achievements has been added.

For a full list see:

https://github.com/pokebotred/pokebotwiki/wiki/Achievements

### • Safari Zone has been added.

### • HMs has been added and can be obtained through quests.

### • Fixed a lot of bugs.

## Patch 69 (8/8/2019)

### • The bot now posts a meme every 8 hours.

### • Ditto can now breed with all pokémons that have an egg-group capable of breeding.

### • Gyms / Contests had their rate increased for Cities.

### • Day Care had its rate decreased a tiny bit for towns / cities.

### • Fixed some bugs with new command aliases.

## Patch 64 - Patch 68 (8/5/2019 - 8/7/2019)

### • This update introduces Pokébot V2.

This is probably the biggest patch and change up until now and thus it was split over multiple days and multiple patches.

### • Travel System

The travel system ensures you will have a Journey throughout the Kanto, Johto and Hoenn region.

This allows you to shape your own adventure!

### • Multi-interaction Posts

There are now always 2 interactions per post instead of 1 as in the past. Certain posts are limited to 1 interaction BUT allows you to choose which part to interact with.

### • !freegift is now Discord only.

### • Day Care / Breeding has been implemented.

### • Contest Halls

Similar to gyms, contest halls will show up for towns/cities that have them. They work similar to contests in the games and includes move combinations etc.

Also simiar to gyms you win ribbons when you have a specified amount of contest point for a specific contest hall.

You can check your ribbons with the `!ribbons` command and you can see your contest points for each contest hall you have participated in using the `!contest` command.

There are a total of 24 ribbons.

### • Nicknames (Discord Only)

### • Gyms now only spawn for the town/city the gym is located in.

### • You can now make sure a pokémon does not evolve by forcing it to never evolve.

This is done with the `!noevolve` command. Using the command on a pokémon twice will negate the effect.

### • !info now shows battle powers for each of your team which is a combination of their combat stats.

### • New filters for !pokemons, !pokemonsall and !pokemonsexcel

### • !badges has been slimmed down to not include graphics of the badges

### • !badgesall will show the same information as !badges but will also include graphics for each badge.

### • !info no longer shows teams.

### • !showteams is the new command to see teams.

### • Pokémons now have genders (Unless they're genderless) - This was required for breeding to work.

### • There are no longer texts in posts as all vital information is visible in the photos posted.

### • Battles no longer heal before/after.

You can however revive a pokémon with potions (Potions can be used in Discord.)

### • Poké Centers has been implemented.

Every time a town or city shows there will **always** be a Poké Center which you can heal your pokémons with the !heal command.

```
!heal
```

### • Locations that have legendary pokémons in the game has a boosted chance of showing legendaries.

Ex. Sky Pillar has a boosted chance of showing Rayquaza, Power Plant has a boosted chance of showing Zapdos etc.

### • A few easter eggs known to people on Discord has been implemented.

### • New move mechanics (Still a lot more to be implemented - so still please report missing move mechanics.)

### • Transform now works.

### • Tons of bug fixes including the "same-evolution" bug.

### • Tons of security fixes.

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