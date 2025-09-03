This a guide to the attributes in the mod, as they can be unintuitive. This is for both modpack and addon makers.

Nothing affects them in the base mod (well the potion effects do but they are unused right now) but I have an addon planned that will use them directly.

# Attribute table

| Attribute | Base value | Range | Positive when | Effect | Expected usage |
| - | - | - | - | - | - |
| `gunswithoutroses:gwr.damage_base` | 0 | -1024;1024 | Higher | Amount **added/substracted** to bullets' base damage before gun multipliers (additive with Impact) | Additive flat amount like +/-1 |
| `gunswithoutroses:gwr.damage_total` | 1 | 0;1024 | Higher | Multiplier to fired bullets' total damage | Multiplicative amount like +/-10% (flat works but looks bad in tooltips) |
| `gunswithoutroses:gwr.fire_delay` | 1 | 0;1024 | Lower | Multiplier to guns' fire delay (multiplicative with Sleight of Hand) | Multiplicative amount like -/+10% (flat works but looks bad in tooltips) |
| `gunswithoutroses:gwr.spread` | 1 | 0;1024 | Lower | Multiplier to guns' spread (multiplicative with Bullseye) | Multiplicative amount like -/+10% (flat works but looks bad in tooltips) |
| `gunswithoutroses:gwr.chance_ammo` | 1 | 0;1 | Lower | Chance that firing consume ammunition (multiplicative with Preserving) | Multiplicative amount like -10% (flat works but looks bad in tooltips) |
| `gunswithoutroses:gwr.knockback` | 0 | 0;1024 | Higher | Bonus knockback on bullet hit (1 = Punch I, 2 = Punch II...); per projectile so stronger on shotguns | Additive flat amount like +1 |
| `gunswithoutroses:gwr.sniper_crit_mult` | 0 | -1024;1024 | Higher | Amount **added/substracted** to snipers' crit multiplier (additive with Deadeye); doesn't work on guns without native sniper crits, and reducing the final multiplier to 1 or less disables sniper crit | Additive flat amount like +/-0.25 |
| `gunswithoutroses:gwr.shotgun_projectiles` | 0 | -1024;1024 | Higher | Amount **added/substracted** to shotguns' projectile count (rounded); doesn't work on guns without native multiprojectiles, can't bring total below 1 | Additive flat amount like +/-1 |

Why do they all have a `gwr.`? Was worried they would not be namespaced properly when I first made them and now I don't wanna rename to break existing uses (I did not know of any but better be safe).

# Examples

* +1 `damage_base`, you fire an Iron Bullet (6 base) with an Iron Gun (no modifier) = 7 damage, with a Diamond Gatling (x0.75 damage) = 5.25 damage.
* -1 `damage_base`, you fire an Iron Bullet with an Iron Gun = 5 damage, with a Diamond Gatling = 3.75 damage.
* +50% (or +0.5) `damage_total`, you fire an Iron Bullet with an Iron Gun = 9 damage, with a Diamond Gatling = 6.75 damage.
* -50% (or -0.5) `damage_total`, you fire an Iron Bullet with an Iron Gun = 3 damage, with a Diamond Gatling = 2.25 damage.
* -50% (or -0.5) `fire_delay`, you fire with an Iron Gun (16 delay) = 8 ticks, with a Diamond Sniper (24 delay) = 12 ticks.
* +50% (or +0.5) `fire_delay`, you fire with an Iron Gun (16 delay) = 24 ticks, with a Diamond Sniper (24 delay) = 36 ticks.
* -50% (or -0.5)  `spread`, you fire with an Iron Gun (2 spread) = 1 spread, with a Diamond Shotgun (6 spread) = 3 spread.
* +50% (or +0.5)  `spread`, you fire with an Iron Gun = 3 spread, with a Diamond Shotgun = 9 spread.
* -30% (or -0.3)  `chance_ammo`, guns will have 30% chance to not use ammo, with Preserving I (33% chance) that stacks multiplicatively to 1-(0.67x0.7) = 53% chance to not use ammo.
* +1 `knockback`, each bullet you fire now has the knockback of Punch I, +1.5 and it would be halfway between Punch I and Punch II (it's linear).
* +0.3 `sniper_crit_mult`, a Diamond Sniper (base x1.5 crit multiplier) would now have x1.8 crit multiplier.
* -0.3 `sniper_crit_mult`, a Diamond Sniper would now have x1.2 crit multiplier.
* +1 `shotgun_projectiles`, a Diamond Shotgun (base 4 projectiles) would now fire 5 projectiles. _(I don't plan to use this attributes because of how much its effect can fluctuate between shotguns, but it's there if anyone wants)_
* -1 `shotgun_projectiles`, a Diamond Shotgun would now fire 3 projectiles.
