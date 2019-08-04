Here are a complete list of commands, their arguments and a short description.

Certain guides explains them much more in detail.

## Facebook Commands

###  !hatch

Can be used once per post and will attempt to hatch one of your eggs that you currently hold in your inventory.

### !changestarter

Changes your starter if you haven't already changed it in the past.

Also your starter must be below level 20.

This will not change an evolved starter!

```
!changestarter NEWSTART
```

```
!changestarter Chikorita
```

### !catch (!catch1 / !catch2)

Will attempt to catch a pokémon.

```
!catch1
!catch2
```

!catch1 is for the pokémon shown on the left.

!catch2 is for the pokémon shown on the right.

### !battlepoke (!battlepoke1 / !battlepoke2)

Battles a pokémon.

```
!battlepoke1
!battlepoke2
```

Aliases:

```
!fightpoke1
!fightpoke2
!combatpoke1
!combatpoke2
!attackpoke1
!attackpoke2
```

!battlepoke1 is for battling the pokémon on the left.

!battlepoke2 is for battling the pokémon on the right.

You can also set your team by using the TEAM_INDEX argument.

```
!battlepoke1 2
```

### !battletrainer (!battletrainer1 / !battletrainer2)

Battles a trainer.

```
!battletrainer1
!battletrainer2
!battletrainer1 TEAM_INDEX
!battletrainer2 TEAM_INDEX
```

Aliases:

```
!fighttrainer1
!fighttrainer2
!combattrainer1
!combattrainer2
!attacktrainer1
!attacktrainer2
```

!battletrainer1 is for battling the trainer on the left.

!battletrainer2 is for battling the trainer on the right.

You can also set your team by using the TEAM_INDEX argument.

```
!battletrainer1 2
```

### !battleleader

Battles the current gym leader.

```
!battleleader
```

Aliases:

```
!fightleader
!combatleader
!attackleader
```

You can also set your team by using the TEAM_INDEX argument.

```
!battleleader 2
```

### !battleplayer

Battles the specified player.

```
!battleplayer TRAINERID
```

```
!battleplayer 28384939002
```

Aliases:

```
!fightplayer
!combatplayer
!attackplayer
```

### !give

Gives a pokémon to the current day care.

```
!give POKEMON
```

```
!give Pikachu
```

### !take

Takes your pokémon back from the Day Care (If you can afford to retrieve it back.)

```
!take POKEMON
```

```
!take Pikachu
```

### !join

Joins the current contest with the specified pokémon.

```
!join POKEMON
```

```
!join Mewtwo
```

### !heal

Heals all your pokémons if there is a poké center shown.

```
!heal
```

### !resetuser

Resets your user. This may only be used once every 24 hours.

### !buy

Buys an item from the current shown Poké Mart or Poké Mall.

```
!buy ITEM
!buy ITEM AMOUNT
```

```
!buy Poké Ball
!buy Thunder Stone 3
```

### !pickup

Picks up an item if there is an item post.

```
!pickup
```

### !referal

Gives a referal point to another player. The player you give it to must have played for at least 1 day.

When a player receives 10 referal points they get a small gift.

```
!referal TRAINERID
```

```
!referal 2239191914
```

### !discord

Begins authentication for Discord.

```
!discord DISCORDUSERNAME
```

**IMPORTANT: YOU MUST INCLUDE THE #XXXX PART OF YOUR USERNAME FROM DISCORD**

```
!discord JohnDoe#2123
```

### !merge

If you've begun a merging process on Discord then this will finalize the merge from that account into this account.

```
!merge TRAINERID
```

```
!merge 12939491
```

## Discord Commands

### !mergeaccount

Will begin the merge between two accounts. Use this if you ex. has been zucced and wants to merge your current user into a new one.

```
!mergeaccount TRAINERID
```

The trainer id must be of the new user you've created.

```
!mergeaccount 83949319
```

### !info

Shows info about your user.

```
!info
```

### !showteams

Shows your current teams or a specific team.

```
!showteams
!showteams TEAM
```

```
!showteams
!showteams 2
```

### !pokestore

Buys something from the Poké Store using Poké Points.

```
!buy ITEM
```

```
!buy Ash
```

### !skin

Changes the skin to a skin the pokémon currently owns or a skin that you currently own on the user.

Note that if the skin is on your user then it will be removed and the pokémon will own the skin.

You cannot transfer the skin from the pokémon to another pokémon etc.

A pokémon with a skin cannot evolve either!

```
!skin POKEMON SKIN
```

### !money

### !badges

### !badgesall

### !freegift

### !inventory

### !tms

### !sellall

### !pokemonsall

### !pokemonsexcel

### !pokemons

### !pokedex

### !baseinfo

### !setbattleitems

### !trade

### !tradeadd

### !tradecancel

### !tradeaccept

### !stats

### !friendship

### !setdefaultfilter

### !setdefaultsort

### !setmove

### !clearmove

### !cleardefaultfilter

### !cleardefaultsort

### !removemove

### !swap

### !clearteam

### !avatar

### !myavatars

### !myskins

### !ribbons

## Shared Commands (Both Facebook And Discord)

### !team

Will add a pokémon to your team at a specific index.

```
!team POKEMON INDEX
```

```
!team Pikachu 2
```

The index can be 1 - 6 since you only have 6 pokémons per team.

### !removefromteam

Removes a pokémon from your current team at a specific index.

```
!removefromteam INDEX
```

```
!removefromteam 2
```

### !setteam

Sets your current team.

```
!setteam TEAM
```

The team you set can be 1 - 4 since you can have a maximum of 4 teams only.

```
!setteam 1
```

### !sellpokemon

Sells a pokémon for money.

```
!sellpokemon POKEMON
```

```
!sellpokemon Gyarados
```

### !sellitem

Sells an item for money.

```
!sellitem ITEM
```

```
!sellitem Poké Ball
```

### !use

Uses an item on a pokémon.

```
!use ITEM POKEMON
```

```
!use Potion Geodude
```

### !sellall

Sells all your pokémons and items unless they are rare, shiny etc.

```
!sellall
```