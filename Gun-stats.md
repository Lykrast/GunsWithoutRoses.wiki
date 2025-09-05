This explains the individual stats on guns.

# All guns

## Damage

Damage is made of 2 parts: a flat bonus and a multiplier. Displayed as `Damage: xA +B`.

* If the flat bonus (B) is not displayed, it's +0.
* If the multiplier (A) is not displayed, it's x1.
* If the line is not displayed at all, then it's +0 x1.

The flat bonus can be increased with the Impact enchantment.

To know the damage that a gun will do, use the formula `((bullet + flatOther) x mult + flatGun*) x multOther` where

* `bullet` is the fired bullet's damage (eg 6 for Iron Bullets),
* `flatOther` is flat bonus damage from other sources, like the `gwr.damage_base` attribute,
* `mult` is the gun's damage multiplier,
* `flatGun` is the gun's damage bonus as seen in its tooltip _(actually internally it's lumped with `flatOther`, the tooltip shows you the "real" amount times the gun's multiplier for convenience)_,
* `multOther` are external damage multiplier, such as a sniper's crit multiplier or the `gwr.damage_total` attribute (these 2 stack multiplicatively btw).

## Fire delay

This is the time in game ticks (1/20th of a second (unless there's lots of lag)) between shots. The tooltip also shows you the RPM, which is the number of shots per minute. Lower fire delay = higher rpm = faster firing.

It can be lowered with the Sleight of Hand enchantment.

Gatlings can have a fire delay with decimals. Since a tick is a tick, you can't have half a tick, it's done by alternating the delay to average out. For example a gatling fire delay of 1.5 means it fires with a delay of 2, 1, 2, 1,... averaging to 1.5.

Also if you hold right click instead of clicking manually when the gun is ready you can have a 1~2 ticks delay. I don't know what's causing that but it's from minecraft.

## Spread

This is the amount of random spread applied to each fired projectile. 1 is the same deviation as a Bow, and it scales linearly from there (eg spread of 2 = 2x as much deviation; spread of 0.5 = 1/2x as much deviation). Lower spread = less deviation = more accurate.

It can be lowered with the Bullseye enchantment.

Snipers have a spread of "None" which means no deviation, the bullets go exactly where you aim. They also can't receive the Bullseye enchantment _(technically any gun with None spread can't receive it)_.

## Chance to not consume ammo

This is a chance that firing will not consume ammunition. Higher chance = less ammo consumed = more shots per stack.

It can be granted to any gun/improved with the Preserving enchantment.

# Unique attributes

These attributes are unique to certain gun classes:

## Projectile count (Shotguns)

This is the amount of projectiles that a single shot will fire. All projectiles are identical and deal the same damage. The tooltip will also provide the maximum damage that a single shot can deal (if all projectiles hit).

_(Technically this can be applied to any gun in code independent of other attributes (like on a gatling) but I haven't done that yet)_

## Sniper crit multiplier

This is a damage multiplier (part of `multOther` on the damage formula above) applied if a projectile fired by a sniper hits an entity above their eye level (it's the blue line on hitboxes when `F3+B`ing). Landing a crit also does particles and sound, and may have bonus effects on some bullets. The tooltip will also tell you the total damage if you hit such a crit.

It can be increased with the Deadeye enchantment, which is exclusive to snipers _(or rather any gun with crit multiplier)_.

_(Technically this can be applied to any gun in code independent of other attributes (like on a gatling) but I haven't done that yet)_

## Charge time (Charge rifles)

This is the time in game ticks (like fire delay) that the charge rifle must be held before it fires. This works like a Bow except you can't fire prematurely and you can't hold a charge, the gun fires the instant it is fully charged. The RPM in the fire delay's line is adjusted to take it into consideration.

It can be lowered with the Quick Charge enchantment (the vanilla Crossbow one), which can be applied to charge rifles.

## Burst rifles

Burst rifles are a bit more complicated. They have 2 extra stats which are linked:

* Burst size, in amount of shots,
* Burst delay, in game ticks (like fire delay).

Burst rifles are used like gatlings, firing with their normal fire delay, but after "burst size" shots or when you release to stop firing they will go on cooldown for "burst delay" ticks, like if you fired a non-gatling gun.

The RPM given next to fire delay is thus the RPM when actively firing, while the average one given next to burst delay is the average if you hold right click (so taking the burst size and delay into account). Use the former for dps within a burst and the latter for long term dps.

Also, their fire delay is static, any modification that would apply to it (like Sleight of Hand) is instead applied to their burst delay.