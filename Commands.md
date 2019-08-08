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

### !takenochanges

Takes your pokémons out from the day care for free but no levels etc. are applied.

```
!takenochanges POKEMON
```

```
!takenochanges Pikachu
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

Shows your current money.

```
!money
```

### !badges

Shows your current badges.

```
!badges
```

### !badgesall

Shows your current badges including images.

```
!badgesall
```

### !freegift

Gives you your daily free gift.

```
!freegift
```

### !inventory

Shows your inventory.

```
!inventory
```

### !tms

Shows your TMs.

```
!tms
```

### !pokemonsall

Shows all your pokémons with their ids.

```
!pokemonsall
```

### !pokemonsexcel

Shows your pokémons in a format that is easily usable with ex. excel.

```
!pokemonsexcel
```

### !pokemons

Shows all your pokémons in a slimmed version that shows level and amount of duplicates.

```
!pokemons
```

### !pokedex

Shows your pokédex.

```
!pokedex
```

### !nickname

Will set the nickname of a pokémon. (Nicknames only show on Discord.)

```
!nickname POKEMON NICKNAME
```

```
!nickname Pikachu Cool Name
```

**Please note that offensive nicknames may get you banned and/or retrieve some other penalties.**

### !clearnickname

Will clear the nickname of a pokémon.

```
!clearnickname POKEMON
```

```
!clearnickname Pikachu
```

### !baseinfo

Shows all base info about a pokémon (returns a json file.)

```
!baseinfo POKEMON
```

```
!baseinfo Pidgey
```

### !setbattleitems

Sets the type of battles your items should be used in.

```
!setbattleitems TYPE
```

```
!setbattleitems pokemon
!setbattleitems trainer
!setbattleitems gym
!setbattleitems player
!setbattleitems none
!setbattleitems all
```

### !trade

Begins a trade with another user.

**WHEN TRADING YOU CANNOT DO ANYTHING ELSE!**

```
!trade TRAINERID
```

```
!trade 288393139
```

### !tradeadd

Adds either a pokémon, an item or money to the trade.

```
!tradeadd POKEMON
!tradeadd ITEM
!tradeadd MONEY
```

```
!tradeadd bb0450db-e0f9-4146-8b58-489812176b37"
!tradeadd Poké Ball
!tradeadd 200
```

### !tradecancel

Cancels your current trade.

```
!tradecancel
```

### !tradeaccept

Accepts the current trade.

This must be used by both trade parties.

```
!tradeaccept
```

### !stats

Shows stats about a pokémon you own.

```
!stats POKEMON
```

```
!stats Charizard
```

### !friendship

Shows the friendship a pokémon have.

```
!friendship POKEMON
```

```
!friendship Eevee
```

### !setdefaultfilter

Sets the default filter for !pokemons, !pokemonsall and !pokemonsexcel

```
!setdefaultfilter FILTER VALUE
```

```
!setdefaultfilter level>= 30
```

### !setdefaultsort

Sets the default sort for !pokemons, !pokemonsall and !pokemonsexcel

```
!setdefaultsort SORT
```

```
!setdefaultsort level
```

### !setmove

Sets the favorite move of a pokémon.

```
!setmove POKEMON MOVE
```

```
!setmove Charizard Fire Blast
```

### !clearmove

Clears the favorite move of a pokémon.

```
!clearmove POKEMON
```

```
!clearmove Blastoise
```

### !cleardefaultfilter

Clears the default filter for !pokemons, !pokemonsall and !pokemonsexcel.

```
!cleardefaultfilter
```

### !cleardefaultsort

Clears the default sort for !pokemons, !pokemonsall and !pokemonsexcel

```
!cleardefaultsort
```

### !removemove

Removes a move from a pokémon.

```
!removemove POKEMON MOVE
```

```
!removemove Pikachu Growl
```

### !swap

Swaps two pokémons from your team with each other.

```
!swap INDEX INDEX
```

```
!swap 1 2
```

### !clearteam

Clears your current team so it's empty for pokémons.

```
!clearteam
```

### !avatar

Sets your current avatar.

```
!avatar AVATAR
```

```
!avatar Cynthia
```

### !myavatars

Shows your current avatars.

```
!myavatars
```

### !myskins

Shows your current skins.

```
!myskins
```

### !ribbons

Shows your current ribbons.

```
!ribbons
```

### !contest

Shows your contest points for each contest hall you have at least 1 win at.

```
!contest
```

### !daycare

Shows information about the day care and what pokémons you have in it etc.

This can also be used to check whether there is an egg or not.

### !achievements

Shows your achievements.

```
!daycare
```

### !trainerid

Just gives you the current trainer id associated with your Discord user.

```
!trainerid
```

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