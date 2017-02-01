To create a trade, you need to create an object with a profession and a career, and an offers object which contains an array of one or more recipe objects.

Each recipe object needs to specify a career level, and needs to contain a buy and a sell object, which each have as a minimum the item and number of items being traded.

This example adds two new trades to the fletcher career, which enabled Fletchers to buy Flint and Feathers at career level 1:

    { 
        Profession:"minecraft:farmer",
        Career:"fletcher",

        Offers:{
            Recipes:[
                {action:"add", buy:{id:"minecraft:feather",Count:{min:15,max:20}},sell:{id:"minecraft:emerald",Count:1},CareerLevel:1},
                {action:"add", buy:{id:"minecraft:flint",Count:{min:16,max:24}},sell:{id:"minecraft:emerald",Count:1},CareerLevel:1}
            ]
        }

    }