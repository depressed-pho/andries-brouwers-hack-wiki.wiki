# Poison

Poison is one of the most annoying hazards of the early game for any player who has not yet gained immunity to it.

There are many ways in which a [Hack](./) character will come into contact with poison. Some monsters such as [killer bees](killer-bee) have a poisonous sting or bite. Poison is also used in many of the traps in the dungeon. Certain kinds of [corpses](corpses) are poisonous, and cause 1 to 15 HP and 1 to 4 strength loss when eaten, but never [instadeath](instadeath), though the HP loss may be enough to kill a player with low health.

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
| Poisoned [dart trap](dart-trap) | 1 in 6 | 1 in 10 hits | 1 in 2 hits will damage strength |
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

Eating one of these will always grant the player a permanent immunity against poison. Aside from wearing a [ring of poison resistance](ring-of-poison-resistance) this is the only way to obtain a poison resistance in this game. Note, however, that poison resistance does _not_ affect [potions of sickness](potion-of-sickness): drinking them still damages strength and HP.

## Strategy

### Poison resistance

The best way to protect yourself from poison is to obtain poison resistance as soon as possible. Intrinsic poison resistance is granted by eating a corpse of either `k` killer bee or `s` scorpion. Both of these corpses are poisonous themselves so it is not advisable to eat them without some way of avoiding or curing the strength loss. It can be avoided by wearing an external source of poison resistance (i.e. a [ring of poison resistance](ring-of-poison-resistance)), and it can be cured by drinking a [potion of restore strength](potion-of-restore-strength).

### Avoiding poison

There are other precautions you can take to protect against specific encounters with poison:

* Zapping a monster with a [wand of cancellation](wand-of-cancellation) causes it to lose the ability to use poisonous attacks against players.
* Unless you know that you can fix the stat loss, don't drink unidentified potions that could be a [potion of sickness](potion-of-sickness).
* Learn what corpses are poisonous, and don't eat them until you have poison resistance.

### Treating attribute loss

Repeated exposure to poison at the beginning of the game is likely to reduce your strength and carrying capacity, thus limiting the [weight](weight) of your [inventory](inventory). You want to find a [potion of restore strength](potion-of-restore-strength) and drink it to regain strength.

### Poisoning weapons

You can hurl poisonous [missiles](missiles) yourself. Missiles become poisoned if [dipped](dip) into a [potion of sickness](potion-of-sickness)—[arrows](arrow), [crossbow bolts](crossbow-bolts), and [darts](dart) may be poisoned this way. This process can be repeated at most 6 times, and each layer of poison does an additional 1 damage.

### Food poisoning versus poisonous corpses

Differences between [food poisoning](food-poisoning) and poisoning from poisonous corpses:

* Food poisoning comes from corpses that have become "tainted" from age (this _does not_ include the corpses of [zombies](zombie)), while poisonous corpses are toxic from the moment they hit the ground.
* Eating a poisonous corpse has an immediate, not necessarily lethal effect, while food poisoning causes [sickness](sickness) that will kill you after a few turns, unless you are able to cure it in time.
* A poisonous corpse will give the message "Ecch - that must have been poisonous!", while food poisoning is indicated by "Ulch - that meat was tainted! You get very sick."
* Poison resistance protects against the effects of eating poisonous corpses. Nothing protects against food poisoning.

Food poisoning can be avoided by eating only fresh corpses. The other type of poisoning can be avoided by learning which corpses are inherently poisonous.

Tainted corpses never inflict poison. A rotting [kobold](kobold) corpse fits both criteria, but it can only induce food poisoning.