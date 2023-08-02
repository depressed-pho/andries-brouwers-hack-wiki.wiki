# Poison

Poison is one of the most annoying hazards of the early game for any player who has not yet gained immunity to it.

There are many ways in which a [Hack](./) character will come into contact with poison. Some monsters such as [killer bees](killer-bee) have a poisonous sting or bite. Certain kinds of [corpses](corpses) are poisonous, and cause 1 to 15 HP and 1 to 4 strength loss when eaten, but never [instadeath](instadeath), though the HP loss may be enough to kill a player with low health.

Poisoning from eating a poisonous corpse is different from [food poisoning](food-poisoning), which is a type of [sickness](sickness).

## Effects

The effects of poison are:

* [HP](HP) loss.
* Loss of [strength](strength).
* Small probability of an [instadeath](instadeath), depending on the type of poison exposure. This probability is per exposure, not per source.

## Statistics

| Source | Chance of poison | Chance of deadly | Chance of stat damage |
| -- | -- | -- | -- |
| Monster attack | varies between monster types | 1 in 10 successful poison attacks | 1 in 2 successful poison attacks will damage strength | 
| Poisonous corpse | 4 in 5 | none | always damages strength, deals d15 HP damage
| [Potion of sickness](potion-of-sickness) | always | none | always damages strength, deals d10 HP damage |

## Poisonous attacks

The following monsters have a poisonous attack:

* `A` [giant ant](giant-ant) - 1 in 2 attacks, damages 1 strength, no chances of instadeath
* `k` [killer bee](killer-bee) - 1 in 3 attacks
* `S` [snake](snake) - 1 in 8 attacks
* `s` [scorpion](scorpion) - 1 in 8 attacks

## Poisonous corpses

The following monsters leave poisonous corpses:

* `A` [giant ant](giant-ant)
* `D` [dragon](dragon)
* `K` [kobold](kobold)
* `S` [snake](snake)
* `V` [vampire](vampire)
* `a` [acid blob](acid-blob)
* `b` [giant beetle](giant-beetle)
* `h` [homunculus](homunculus)
* `k` [killer bee](killer-bee)
* `s` [scorpion](scorpion)

Note that a corpse being poisonous is independent of its monster having poison resistance and/or granting poison resistance when eaten.

## Corpses granting poison resistance

The following monsters leave corpses that grants poison resistance when eaten:

* `k` [killer bee](killer-bee)
* `s` [scorpion](scorpion)

Eating one of these will always grant the player a permanent immunity against poison. This is the only way to obtain a poison resistance in this game. Note, however, that poison resistance does _not_ affect [potions of sickness](potion-of-sickness) possibly due to a bug: drinking them still damages strength and HP.