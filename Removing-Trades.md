To remove a trade, you need to create an object with a profession and a career, and an offers object which contains an array of one or more recipe objects.

Each recipe object needs to specify a career level, and needs to contain a buy and a sell object, which each have as a minimum the item traded.

The system will then find a trade which matches the items for that career and career level, and remove it from the registry.

Here is an example of removing the rotten flesh trade from the Cleric:

    { 
        Profession:"minecraft:priest", 
        Career:"cleric",

        Offers:{
            Recipes:[
                {
                    action:"remove", CareerLevel:1,
                    buy:{
                        id:"minecraft:rotten_flesh"
                    },
                    sell:{
                        id:"minecraft:emerald"
                    }
                }
            ]
        }
    }
