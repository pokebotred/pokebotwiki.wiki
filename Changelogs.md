Here is an official list of all our changelogs since introducing changelogs.

This allows you to read about our newest updates.

Changelogs were introduced at patch 52.

---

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