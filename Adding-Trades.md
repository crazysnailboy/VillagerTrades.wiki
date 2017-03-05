To create a trade, you need to create an object with a profession and a career, and an offers object which contains an array of one or more recipe objects.

Each recipe object needs to specify a career level, and needs to contain a buy and a sell object, which each have as a minimum the item and number of items being traded.

The format of these trades should be familiar to anybody who's used the /summon command to summon a villager with custom trades, as the syntax is very similar with only a couple of differences.

[Basic Trades](#basic-trades)

[Damage Values](#damage-values)

[Random Enchantments and Potion Effects](#random-enchantments-and-potion-effects)

[Items with NBT Data](#items-with-nbt-data)

[Items and Emeralds for Items](#items-and-emeralds-for-items)

[Multiple Choice Trades](#multiple-choice-trades)

[Adding Chance to Trades](#adding-chance-to-trades)

[Maximum Uses and Rewarding XP](#maximum-uses-and-rewarding-xp)


### Basic Trades

This example adds two new trades to the fletcher career, which enabled Fletchers to buy Flint and Feathers at career level 1:

```
{ 
	Profession:"minecraft:farmer",
	Career:"fletcher",

	Offers:{
		Recipes:[
			{
				action:"add", CareerLevel:1,
				buy:{
					id:"minecraft:feather",
					Count:{min:15,max:20}
				},
				sell:{
					id:"minecraft:emerald",
					Count:1
				}
			},
			{
				action:"add", CareerLevel:1,
				buy:{
					id:"minecraft:flint",
					Count:{min:16,max:24}
				},
				sell:{
					id:"minecraft:emerald",
					Count:1
				}
			}
		]
	}
}
```

To make a trade where the villager is selling items rather than buying them, simply switch the buy item and the sell item around so that the buy item is an emerald.

This example shows a Butcher selling cookef beef at career level 2:

```
{ 
	Profession:"minecraft:butcher", 
	Career:"butcher",

	Offers:{
		Recipes:[
			{
				action:"add", 
				CareerLevel:2,
				buy:{
					id:"minecraft:emerald",
					Count:1
				},
				sell:{
					id:"minecraft:cooked_beef",
					Count:{min:5,max:7}
				}
			}
		]
	}
}
```

### Damage Values

You can use damage values to specify particular subitems to trade with villagers.

This example shows a villager called a Dyer who will buy Rose Red or Cactus Green dye at career level 1:

```
{ 
	Profession:"vtt:dyer", 
	Career:"dyer",

	Offers:{
		Recipes:[
			{
				action:"add", 
				CareerLevel:1,
				buy:{
					id:"minecraft:dye",
					Damage:1,
					Count:{min:15,max:20}
				},
				sell:{
					id:"minecraft:emerald",
					Count:1
				}
			},
			{
				buy:{
					id:"minecraft:dye",
					Damage:2,
					Count:{min:15,max:20}
				},
				sell:{
					id:"minecraft:emerald",
					Count:1
				}
			}
		]
	}
}
```


### Random Enchantments and Potion Effects

As with vanilla trades where a random enchantment will be placed on certain objects sold - Swords from Weapon Smiths for example - you can create your own trades which apply the same random enchament logic.

This example shows a Tool Smith selling an diamond shovel with a random enchantment at career level 3:

```
{ 
	Profession:"minecraft:smith", 
	Career:"tool",

	Offers:{
		Recipes:[
			{
				action:"add", 
				CareerLevel:3,
				buy:{
					id:"minecraft:emerald",
					Count:{min:12,max:15}
				},
				sell:{
					id:"minecraft:diamond_shovel",
					Count:1,
					tag:{ench:"random"}
				}
			}
		]
	}
}
```

As an extension of this, it's also possible to trade items with random potion effects. This could include potions (obviously!) or tipped arrows, or any other items where a potion effect is appropriate.

Here is another example using the Fletcher - this time he sells tipped arrows with a random potion effect at career level 3:

```
{ 
	Profession:"minecraft:farmer",
	Career:"fletcher",

	Offers:{
		Recipes:[
			{
				action:"add", 
				CareerLevel:3,
				buy:{
					id:"minecraft:emerald",
					Count:{min:4,max:8}
				},
				sell:{
					id:"minecraft:tipped_arrow",
					Count:1,
					tag:{Potion:"random"}
				}
			}
		]
	}
}
```

_**Important:**_ NBT field names are case-sensitive. In an effort to be consistent with Minecraft, which isn't consistent with itself, the "ench" tag is lower case, while the "Potion" tag is capitalised.


### Items with NBT Data

You can use the tag object to specify NBT data for the items being bought or sold.

Here is an example of a custom villager called an Author, who sells books with stories in them at career level 1:

```
{ 
	Profession:"vtt:author", 
	Career:"author",

	Offers:{
		Recipes:[
			{
				action:"add", CareerLevel:1,
				buy:{
					id:"minecraft:emerald",
					Count:{min:5,max:5}
				},
				sell:{
					id:"minecraft:written_book",
					Count:1,
					tag:{
						title:"An Amazing Book",
						author:"A. Villager",
						generation:1,
						pages:[
							"{text:\"Once upon a time\",color:black}",
							"{text:\"They lived happily every after\",color:black}"
						]
					}
				}
			}
		]
	}
}
```

### Items and Emeralds for Items

In the same way that Fishermen will trade you raw fish and emeralds for cooked fish, or Librarians will trade books and emeralds for enchanted books, you can create trades which allow items and emeralds to be traded for other items.

Here is an example of our Necromancer who will take mob heads and emeralds, and give you spawn eggs in return:

```
{ 
	Profession:"minecraft:priest", 
	Career:"necromancer",

	Offers:{
		Recipes:[
			{
				action:"add", CareerLevel:1,
				buy:{
					id:"minecraft:skull",
					Count:1,
					Damage:0
				},
				buyB:{
					id:"minecraft:emerald",
					Count:{min:8,max:12}
				},
				sell:{
					id:"minecraft:spawn_egg",
					Count:1,
					tag:{EntityTag:{id:"minecraft:skeleton"}}
				}
			},
			{
				action:"add", CareerLevel:1,
				buy:{
					id:"minecraft:skull",
					Count:1,
					Damage:2
				},
				buyB:{
					id:"minecraft:emerald",
					Count:{min:8,max:12}
				},
				sell:{
					id:"minecraft:spawn_egg",
					Count:1,
					tag:{EntityTag:{id:"minecraft:zombie"}}
				}
			}
		]
	}
}
```

### Multiple Choice Trades

A multiple choice trade is one whereby an array of items can be specified, and the system will choose one item from the list to apply to a villager. This way, not all villagers of the same career will have the same items for sale.

[Multiple Choice with Arrays of Properties](#multiple-choice-with-arrays-of-properties)

[Multiple Choice with Arrays of Objects](#multiple-choice-with-arrays-of-objects)


#### Multiple Choice with Arrays of Properties

The id, Count, Damage and tag properties can be specified as arrays rather than values or objects.

Here is an example of an Armorer who will sell one of a Diamond Helmet, Diamond Chestplate, Diamond Leggings or Diamond Boots:

```
{ 
	Profession:"minecraft:smith", 
	Career:"armor",

	Offers:{
		Recipes:[
			{
				action:"remove", CareerLevel:3, 
				buy:{
					id:"minecraft:emerald"
				},
				sell:{
					id:"minecraft:diamond_chestplate"
				}
			},
			{
				action:"add", CareerLevel:3, 
				buy:{
					id:"minecraft:emerald",
					Count:[
						{min:10,max:12},
						{min:16,max:19},
						{min:14,max:17},
						{min:8,max:10}
					]
				},
				sell:{
					id:[
						"minecraft:diamond_helmet",
						"minecraft:diamond_chestplate",
						"minecraft:diamond_leggings",
						"minecraft:diamond_boots"
					],
					Count:[1,1,1,1],
					tag:{ench:"random"}
				}
			}
		]
	}
}
```
Note that the buy count and sell count are also arrays. These are applied to the items being traded by selecting the element from the same position as the selected item. So a Diamond Helmet will be sold for between 10 and 12 emeralds, a chestplate for between 16 and 19, and so on.

#### Multiple Choice with Arrays of Objects

Multiple choice trades can also be performed by specifying arrays rather than objects for the buy, buyB and sell elements.

Here is an example of a brewer who will trade either Carrots and Emeralds for Golden Carrots, or Melons and Emeralds for Glistering Melons:

```
{ 
	Profession:"vtt:brewer",
	Career:"brewer",

	Offers:{
		Recipes:[
			{
				action:"add", CareerLevel:1, 
				buyB:{id:"minecraft:emerald",Count:1},
				buy:[
					{id:"minecraft:carrot",Count:1},
					{id:"minecraft:melon",Count:1}
				],
				sell:[
					{id:"minecraft:golden_carrot",Count:1},
					{id:"minecraft:speckled_melon",Count:1}
				]
			}
		]
	}
}
```

If the arrays are the same length, the same index will be used for each. If the arrays are different lengths, a random element will be chosen from each array.


### Adding Chance to Trades

Trades can be specified with an element of chance as to whether the trade will be applied to a villager or not. This is done by specifying a numeric value between 0 and 1, with 1 being 100% and 0 being 0%.

Here's another example of an Armorer, but this time there's a 25% chance of each piece of Diamond Armour being available for purchase. This means that some Armorers might sell none, some might sell one, or two, or more. 

```
{ 
	Profession:"minecraft:smith", 
	Career:"armor",

	Offers:{
		Recipes:[
			{
				action:"remove", CareerLevel:3, 
				buy:{
					id:"minecraft:emerald"
				},
				sell:{
					id:"minecraft:diamond_chestplate"
				}
			},
			{
				action:"add", CareerLevel:3, chance:0.25,
				buy:{
					id:"minecraft:emerald",
					Count:{min:10,max:12}
				},
				sell:{
					id:"minecraft:diamond_helmet",
					Count:1,
					tag:{ench:"random"}
				}
			},
			{
				action:"add", CareerLevel:3, chance:0.25, 
				buy:{
					id:"minecraft:emerald",
					Count:{min:16,max:19}
				},
				sell:{
					id:"minecraft:diamond_chestplate",
					Count:1,
					tag:{ench:"random"}
				}
			},
			{
				action:"add", CareerLevel:3, chance:0.25, 
				buy:{
					id:"minecraft:emerald",
					Count:{min:14,max:17}
				},
				sell:{
					id:"minecraft:diamond_leggings",
					Count:1,
					tag:{ench:"random"}
				}
			},
			{
				action:"add", CareerLevel:3, chance:0.25, 
				buy:{
					id:"minecraft:emerald",
					Count:{min:8,max:10}
				},
				sell:{
					id:"minecraft:diamond_boots",
					Count:1,
					tag:{ench:"random"}
				}
			}
		]
	}
}
```

###Maximum Uses and Rewarding XP

As when summoning villagers, you can specify for each trade the number of times it can be used before it becomes disabled, and whether or not that trade rewards the player with XP.

Here is an example of a Nitwit villager trading poisionous potatoes, but with no XP being rewarded and the maximum uses being set:

```
{ 
	Profession:"minecraft:nitwit", 
	Career:"nitwit",

	Offers:{
		Recipes:[
			{
				action:"add", CareerLevel:1, maxUses:9999999, rewardExp:false,
				buy:{
					id:"minecraft:poisonous_potato",
					Count:{min:15,max:19}
				},
				sell:{
					id:"minecraft:emerald",
					Count:1
				}
			}
		]
	}
}
```