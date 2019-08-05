There are 3 ways to view your pokémons with the key difference being how the output is displayed.

* !pokemons will show your pokémons grouped together by duplicates.
* !pokemonsall will show all your pokémons, including duplicates with their Poké ID shown.
* !pokemonsexcel is similar to !pokemonsall but displays the pokémons in a format easily usable with ex. excel.

### !pokemons output

```
Pokemons: Rapidash (LV: 28), Krabby (Amount: 3, LV-L: 4, LV-H: 14), Mankey (Amount: 2, LV-L: 9, LV-H: 11), Cubone (SHINY) (Amount: 3, LV-L: 3, LV-H: 13), Venonat (LV: 11), Raticate (LV: 33), Bellsprout (Amount: 2, LV-L: 9, LV-H: 9), Kabuto (Amount: 2, LV-L: 7, LV-H: 11), Squirtle (Amount: 3, LV-L: 6, LV-H: 9), Hoothoot (Amount: 3, LV-L: 1, LV-H: 16), Spearow (Amount: 2, LV-L: 9, LV-H: 11), Slowbro (LV: 24)
```

### !pokemonsall output

```
Pokemons: Rapidash (LV: 28, Poké ID: bb0450db-e0f9-4146-8b58-489812176b37), Krabby (LV: 14, Poké ID: 5dfb8ca1-d5f5-434c-ab68-a54ffad2cafe), Mankey (LV: 11, Poké ID: 67a8ca1d-c999-49c2-b51e-956a71db70f0), Cubone (SHINY) (LV: 13, Poké ID: d0bf22f9-bd8e-4cff-8e6f-4cb079448d7d), Venonat (LV: 11, Poké ID: de1fd063-b4d1-4a3f-88e6-7a9c49face52), Raticate (LV: 33, Poké ID: 41773630-c379-4a25-bdb0-5a60585bba34), Bellsprout (LV: 9, Poké ID: 10b889d1-ff49-49ba-a23a-a3ec261410c7), Kabuto (LV: 7, Poké ID: 17012066-ec93-4644-8a1c-51581fca09f2), Squirtle (LV: 9, Poké ID: 72f0abb8-02e9-41c5-8527-f7bbb22b7d02), Hoothoot (LV: 8, Poké ID: 3d45efda-8015-4b39-a799-6c5a76fbab37), Spearow (LV: 9, Poké ID: d5a7ba56-4152-4815-bb6c-2ca1fb70680c), Slowbro (LV: 24, Poké ID: 90d497c3-a941-417f-933b-92de0a57ab64)
```

### !pokemonsexcel output

```
Pokemons: Rapidash (LV: 28, Poké ID: bb0450db-e0f9-4146-8b58-489812176b37); Krabby (LV: 14, Poké ID: 5dfb8ca1-d5f5-434c-ab68-a54ffad2cafe); Mankey (LV: 11, Poké ID: 67a8ca1d-c999-49c2-b51e-956a71db70f0); Cubone (SHINY) (LV: 13, Poké ID: d0bf22f9-bd8e-4cff-8e6f-4cb079448d7d); Venonat (LV: 11, Poké ID: de1fd063-b4d1-4a3f-88e6-7a9c49face52); Raticate (LV: 33, Poké ID: 41773630-c379-4a25-bdb0-5a60585bba34); Bellsprout (LV: 9, Poké ID: 10b889d1-ff49-49ba-a23a-a3ec261410c7); Kabuto (LV: 7, Poké ID: 17012066-ec93-4644-8a1c-51581fca09f2); Squirtle (LV: 9, Poké ID: 72f0abb8-02e9-41c5-8527-f7bbb22b7d02); Hoothoot (LV: 8, Poké ID: 3d45efda-8015-4b39-a799-6c5a76fbab37); Spearow (LV: 9, Poké ID: d5a7ba56-4152-4815-bb6c-2ca1fb70680c); Slowbro (LV: 24, Poké ID: 90d497c3-a941-417f-933b-92de0a57ab64)
```

## Filters

When using the commands you can filter pokémons using different type of filters.

To apply a filter you simply specify the filter and a value as the argument for the filter.

Ex.

```
!pokemons type water
```

Where **type** is the filter and **water** is the value.

There are the following filters available.

## level>

Level must be above.

```
!pokemons level> 40
```

## level>=

Level must be above or equal.

```
!pokemons level>= 50
```

## level<

Level must be below.

```
!pokemons level< 20
```

## level<=

Level must be below or equal.

```
!pokemons level<= 25
```

## level

Same as level>=.

```
!pokemons level 50
```

## shiny

Filters whether pokémons are shiny or not.

```
!pokemons shiny true
!pokemons shiny false
```

## toughness

Filters by toughness.

```
!pokemons toughness 10
```

## beauty

Filters by beauty.

```
!pokemons beauty 10
```

## cleverness

Filters by cleverness.

```
!pokemons cleverness 10
```

## cuteness

Filters by cuteness.

```
!pokemons cuteness 10
```

## coolness

Filters by coolness.

```
!pokemons coolness 10
```

## type

Filters by type.

```
!pokemons type water
```

## !type

Filters by type not matching.

```
!pokemons !type water
```

## attack

Filters by attack.

```
!pokemons attack 100
```

## defense

Filters by defense.

```
!pokemons defense 100
```

## speed

Filters by speed.

```
!pokemons speed 100
```

## specialattack

Filters by special-attack.

```
!pokemons specialattack 100
```

## specialdefense

Filters by special-defense.

```
!pokemons specialdefense 100
```

## evolved

Filters by whether the pokémons are evolved or not.

```
!pokemons evolved true
!pokemons evolved false
```

## baby

Filters by whether the pokémons are babies or not.

```
!pokemons baby true
!pokemons baby false
```

## friendship

Filters by friendship.

```
!pokemons friendship 200
```

## duplicate

Filters by whether pokémons are duplicated or not.

```
!pokemons duplicate true
!pokemons duplicate false
```

## Sort

When filtering you can also sort the pokémons by stating a sort name.

All sorts are the same as filter names except for **level** only having one variant that is **level** and not ex. **level>**.

```
!pokemons type water level
```

Will show only water types sorted by level from lowest to highest.