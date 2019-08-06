With Pokébot V2 breeding has been implemented.

It works like in the game where two pokémons that can breed together needs to be placed in the day care.

To place a Pokémon simply use the **!give** command on a day care post and to retrieve one again use the **!take** command.

```
!give POKEMON
!take POKEMON
```

```
!give Pikachu
!take Pikachu
```

There is an initial cost of 250p to retrieve a pokémon and an additional 600p per level it has increased.

If you cannot afford to take your Pokémon out then you can take it out for free but no changes will be applied to it such as gained levels etc.

You can do that with the **!takenochanges** command.

```
!takenochanges Pikachu
```

You can also set a limit on how many levels your pokémons can level up in the day care. This can help avoiding a high price when attempting to retrieve the pokémon again. This can be done on Discord using the `!setdaycarelimit` command.

```
!setdaycarelimit LIMIT
```

Ex.

```
!setdaycarelimit 10
```

**Pokémons will lose 1 friendship point per hour they are left in the day care regardless if you use !take or !takenochanges.**

Two pokémons in the day care will automatically breed if able to with a 15% chance per 6 hours they are in there.

There can only be one egg at a time.

From Discord you can use the **!daycare** command which will give you information about your current pokémons in the day care and will also notify you if there is an egg.

```
!daycare
```

To retrieve an egg simply use the **!take** command but instead of specifying a Pokémon simply specify **egg**

```
!take egg
```

It costs 250p to retrieve an egg.

Day Care Post:

![Calem](https://github.com/pokebotred/pokebotwiki/blob/master/media/daycare.jpg?raw=true)