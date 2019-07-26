Here is an official list of all our changelogs since introducing changelogs.

This allows you to read about our newest updates.

Changelogs were introduced at patch 52.

Please consider supporting us on Patreon for future updates and in-game perks:

https://www.patreon.com/pokebotred

---

## Patch 58 (7/26/2019)

### • Lots of new move mechanics (This is the first update with the first batch of new move mechanics from gen 2 / gen 3)

* This includes moves with weather changes, curse etc.
* Please still report missing move mechanics!

### • Fixed setting new team for battles when the current team is empty.

### • Wild pokémons will now have a minor randomized stat change (which means they can become weaker/stronger than usual)

### • Fixed Day/Night not changing properly

### • Pokémons no longer recover when they are switched out

### • Teleport used by a wild pokémon will have it teleport away

### • Fixed type table

### • !badges has been slimmed down (No longer shows images)

### • !badgesall has been implemented shows images for all the badges

### • !friendship has been implemented which works like !stats but only displays the friendship of it

### • Moves learned when leveled up now shows in the message during levels up in battles.

### • New battle system (Battle V3)

Please report any issues with the new battle system if you have found some inconsistency with between the old system and the new one.

### • !info can now take a secondary parameter to only display a specific team.

```
!info 2
```

### • !team will now replace the current pokémon at the index

### • !swap has been implemented which can swap two indexes in the team

### • Fixed a lot of bugs

## Patch 57 (7/25/2019)

### • Day/Night has been implemented. It changes approximately every 6 hours. It's identifiable by an icon in the top-right corner of images uploaded by the bot.

Day:

![Day](https://github.com/pokebotred/pokebotwiki/blob/master/media/day.png?raw=true)

Night:

![Night](https://github.com/pokebotred/pokebotwiki/blob/master/media/night.png?raw=true)

### • Umbreon and Espeon is now available by evolving Eevee.

To get Umbreon, Eevee must love you and be evolved using a moon stone during night.

To get Espeon, Eevee must love you and be evolved using a sun stone during day.

### • Shedinja has been added as an extra evolution to Nincada when you have at least 1 regular Poké Ball in your inventory and Nincada.

Shedinja will have similar abilities to what it has in the games. Ex. 1 hp but only super effective moves can hit it.

### • Hatching pokémons now adds 100 friendship points instead of 25 as before.

## Patch 56 (7/25/2019)

### • Fixed Aurora Beam

### • Fixed the type table integration (again)

### • Added Magnitude's mechanics

## Patch 55 (7/25/2019)

### • Fixed the type table integration for pokémons with multiple types.

### • Traded pokémons will now be at -25 friendship.

### • Changed the graphical layout of wild pokémons (Smaller font for stats + level on the same line as name.)

## Patch 54 (7/24/2019)

### • Gen II and Gen III moves has been added along with TMs from those generations.

**Gen II** tms has a prefix of **1** Ex. **TM50** in **Gen II** is named **TM150**

**Gen III** tms has a prefix of **2** Ex. **TM50** in **Gen III** is named **TM250**

*Please note that some move mechanics may not work as intended and/or not be implemented. Please report them in the bug report channel on Discord so we can fix them / implement them.* 

## Patch 53.2 (7/23/2019)

### • Fixed major bug with learnsets for all pokémons which means some pokémons learned moves that were removed from them.

## Patch 53.1 (7/23/2019)

### • Fixed filters and sort

### • Boosted stats now shows with !stats

### • Shiny Pokémons had their stats boosted by 18

## Patch 53 (7/23/2019)

### • Filter for team and friendship has been added.

*team* works like *evolved* and *baby* by using a boolean value.

*friendship* works like *attack* etc. by using a numeric value.

```
!pokemons team false
!pokemons friendship 100
```

### • Sorting has also been added with the filtering.

Sorting names

* attack
* defense
* speed
* specialattack
* specialdefense
* level
* type
* team
* friendship

Sorting is the second argument of the *!pokemons* commands.

The following will filter by water types and sort by level from lowest to highest.

```
!pokemons type water level
```

### • Dream Eater will only be used when the pokémon is asleep (unless it's set as favorite move.)

### • Merging accounts now works with accounts older than 24 hours.

### • !freegift has been nerfed a little bit.

### • !freegift now works on Discord too.

### • You can now use the !baseinfo command to get base information about a pokémon

The information will include move learnset etc.

```
!baseinfo Pikachu
```

### • You can set a default filter using the !setdefaultfilter command

```
!setdefaultfilter level 50
```

Which means every time you use !pokemons it will use the default filter.

### • You can clear the default filter using the !cleardefaultfilter command

### • You can set the default sort using the !setdefaultsort command

```
!setdefaultsort level
```

Which means the sorting of pokémons will always be by level from lowest to highest.

### • You can clear the default sort using the !cleardefaultsort command

### • Legendary Pokémons had their stats boosted.

## Patch 52 (7/22/2019)

### • We now have a changelog that can help highlighting patches to the bot.

### • Fixed the healing value of Dream Eater, Absorb, Mega Drain etc.

### • Fixed missing TM move (Soft Boiled) (TM41).

### • Added an extra optional argument to !battle, !attack, !combat and !fight that allows you to set a team.
```
!battle 3
```

Is the same as

```
!setteam 3
!battle
```

### • Added filters to !pokemons, !pokemonsall and !pokemonsexcel.

Filters are:

* attack
* defense
* speed
* specialattack
* specialdefense
* level
* evolved
* baby
* type

**attack, defense, speed, specialattack** and **specialdefense** all takes numbers as arguments. It will show all pokémons that have stats equal-to or above the specified value. They are also sorted from lowest to highest stats in the list.

```
!pokemons attack 150
!pokemons level 50
```

**evolved** and **baby** takes a boolean value (true/false)

```
!pokemons evolved true
!pokemons baby false
```

**type** takes a type as argument.

```
!pokemons type water
!pokemons type fairy
```

### • Fixed exp only giving half the exp displayed (for very happy / in-love pokémons.)

### • Fixed missing baby pokémon statuses for Togepi, Wynaut and Azurill.