To create a profession, you need a profession object which includes a name, and two texture paths - one for the villager texture and one for the zombie texture.

You also need to provide an array of one or more career names.


    {
        profession: {
            name: "vtt:tinkerer",
            texture: "vtt:textures/entity/villager/tinkerer.png",
            zombieTexture: "minecraft:textures/entity/zombie_villager/zombie_farmer.png"
        },
        careers: [
            "tinkerer"
        ]
    }