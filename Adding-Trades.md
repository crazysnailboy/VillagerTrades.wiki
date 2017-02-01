To create a trade, you need to create an object with a profession and a career, and an offers object which contains an array of one or more recipe objects.

Each recipe object needs to specify a career level, and needs to contain a buy and a sell object, which each have as a minimum the item and number of items being traded.

[Basic Buying and Selling Trades](#Basic-Buying-and-Selling-Trades)

[Random Enchantments and Potion Effects](#Random-Enchantments-and-Potion-Effects)



### Basic Buying and Selling Trades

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

### Random Enchantments and Potion Effects

As with vanilla trades where a random enchantment will be placed on certain objects sold - Swords from Weapon Smiths for example - you can create your own trades which apply the same random enchament logic.

This example shows a Tool Smith selling an diamond sword with a random enchantment at career level 3:

    { 
        Profession: "minecraft:smith", 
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

Here another example using the Fletcher - this time he sells tipped arrows with a random potion effect at career level 3:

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


