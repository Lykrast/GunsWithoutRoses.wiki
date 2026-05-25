Documenting the item tags in the mod. If you make an addon please fill them appropriately with your new stuff.

Only two of them have actual gameplay function: `gunswithoutroses:bullet_base`. It's Iron Bullets and anything equivalent (tune in for the future to see what else will be there). It's used for

* Crafting Blazing/Explosive Bullets,
* Being autoconverted into Blazing Bullets by the Blaze Gun.

The other is `gunswithoutroses:bullet` which contains all bullets and is also what is allowed to be put inside the Bullet Bag (please don't put the Bullet Bag in it).

All others tag have no gameplay function and are simply to help search in EMI/JEI for now. So it's not a big deal if you forget to fill them.

* `gunswithoutroses:gun` contains all guns, although you should **fill the subcategories instead of this one directly**.
* `gunswithoutroses:gun/pistol` guns that don't fit in any other subcategory, like the Iron Gun.
* `gunswithoutroses:gun/shotgun` guns that fire multiple projectiles per shot, like the Diamond Shotgun.
* `gunswithoutroses:gun/sniper` guns with the headshot multiplier (and are mostly expected to have no spread), like the Diamond Sniper.
* `gunswithoutroses:gun/gatling` guns that fire continuously when used, like the Diamond Gatling.
* `gunswithoutroses:gun/burst` guns that fire in a short burst when used before having a normal cooldown, base GWR will probably not add any.
* `gunswithoutroses:gun/charge` guns that require charging before firing, like a Bow, base GWR will probably not add any.

Technically nothing prevents you from overlapping shotgun sniper and gatling on the same gun. I don't do that but if you do maybe add them to all relevant subtags?

There are also `gunswithoutroses:is_bullet` tag for both damage type and entity type (starting at version 2.5.0). If you're making an addon please fill them appropriately.

* The damage one is for damage type that are considered to be dealt by a gun (currently just 1); used for the knockback reduction and By Powder and Steel's Marksblades.
* The entity one is for the different projectiles (in base GWR the normal and piercing projectiles). It's not used in base GWR but for example you can add that tag to the aether's entity tag so that guns do normal damage in the Aether.