# Burgered

## Making vanilla items into ingredients
You can make any vanilla (or modded item) into a burger ingredient with datapacks!

In the \<namespace\> folder create a new folder called `burgered/stackables`

In this folder create a json file, call it whatever you want.

The json content should have the following properties:
 - customName: String (translation key to replace the item name) 
 - hunger: Int
 - item: Item Identifier
 - saturation: Float
 - statusEffect: List of `StatusEffectEntry`s
 - eatEvent: Action id performed when the item is ate (Currently only `burgered:none` is supported)

StatusEffectEntry:
 - effect: Effect
 - probability: Float (0..1)

Effect: 
 - amplifier: Int
 - duration: Int (in ticks)
 - id: Effect Id
 - show_icon: Boolean

Craft vanilla items into burger ingredients with the following recipe!: <br>
Simply replace the nether warts with your desired item!

![](https://cdn.modrinth.com/data/J8ozcPak/images/182d768040b5b7fd6be773bc89582d152ce367bd.png)