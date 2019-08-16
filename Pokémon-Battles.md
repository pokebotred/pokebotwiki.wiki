Pokémon Battles are roughly based on the same principals as in the games with move mechanics being the same etc.

Missing move mechanics should be reported as bugs here:

https://github.com/pokebotred/pokebotwiki/issues

---

The core difference between the games and Pokébot is that there are a round limit to avoid battles taking too long.

This limit is currently at 63 for trainer/gym/leader/special trainer battles, 41 for wild pokémon battles and 51 for player battles.

The limit changes over time and is constantly being re-evaluated and based on post timings.

---

To battle you simply use the !battle command which can also be specified like !battle1 or !battle2 where 1 means left and 2 means right.

Always keep an eye out on the post whether you need to type !battle, !battle1 or !battle2.

For more information about what battle posts look like check out:

https://github.com/pokebotred/pokebotwiki/wiki/Post-Layout

---

Battles are always sub-comments to your command comment.

Example of a battle:

```
HASAN UDIN VS JIGGLYPUFF
----

HASAN UDIN: GO DRAGONITE (LV. 74)!
DRAGONITE: 210/250 HP | JIGGLYPUFF: 144/144 HP | Round: 1
DRAGONITE used DRAGON RAGE
The attack dealt 40 damage to JIGGLYPUFF.
DRAGONITE: 210/250 HP | JIGGLYPUFF: 104/144 HP | Round: 2
JIGGLYPUFF used ROLLOUT
SUPER EFFECTIVE!
The attack dealt 11 damage to DRAGONITE.
DRAGONITE: 199/250 HP | JIGGLYPUFF: 104/144 HP | Round: 3
DRAGONITE used ICE BEAM
DRAGONITE loves you which made the attack stronger! (x3)
The attack dealt 1317 damage to JIGGLYPUFF.
JIGGLYPUFF has fainted.
DRAGONITE received 52 EXP. Your team received approximately between 13 and 26 EXP | 4982 / 6430 EXP
RHYDON has learned: LEER
RHYDON has advanced to LV. 55
Congratulations, you've won the fight against JIGGLYPUFF!

Trainer ID: 2138073482969579
```