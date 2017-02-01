To create a trade, you need to create an object with a profession and a career, and an offers object which contains an array of one or more recipe objects.

Each recipe object needs to specify a career level, and needs to contain a buy and a sell object, which each have as a minimum the item and number of items being traded.

The format of these trades should be familiar with anybody who's used the /summon command to summon a villager with custom trades, and the syntax is very similar with only a couple of differences.

[Basic Trades](#basic-trades)

[Damage Values](#damage-values)

[Random Enchantments and Potion Effects](#random-enchantments-and-potion-effects)

[Items with NBT Data](#items-with-nbt-data)

[Items and Emeralds for Items](#items-and-emeralds-for-items)


### Basic Trades

This example adds two new trades to the fletcher career, which enabled Fletchers to buy Flint and Feathers at career level 1:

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

To make a trade where the villager is selling items rather than buying them, simple switch the buy item and the sell item around so that the sell item is an emerald.

This example shows a Butcher selling cookef beef at career level 2:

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


### Damage Values

You can use damage values to specify particular subitems to trade with villagers.

This example shows a villager called a Dyer who will buy Rose Red or Cactus Green dye at career level 1:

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



### Random Enchantments and Potion Effects

As with vanilla trades where a random enchantment will be placed on certain objects sold - Swords from Weapon Smiths for example - you can create your own trades which apply the same random enchament logic.

This example shows a Tool Smith selling an diamond sword with a random enchantment at career level 3:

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

As an extension of this, it's also possible to trade items with random potion effects. This could include potions (obviously!) or tipped arrows, or any other items where a potion effect is appropriate.

Here is another example using the Fletcher - this time he sells tipped arrows with a random potion effect at career level 3:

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
                        tag:{potion:"random"}
                    }
                }
            ]
        }
    }


### Items with NBT Data

You can use the tag object to specify NBT data for the items being bought or sold.

Here is an example of a custom villager called an Author, who sells books with stories in them at career level 1:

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


### Items and Emeralds for Items

In the same way that Fishermen will trade you raw fish and emeralds for cooked fish, or Librarians will trade books and emeralds for enchanted books, you can create trades which allow items and emeralds to be traded for other items.

Here is an example of our Necromancer who will take mob heads and emeralds, and give you spawn eggs in return:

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
