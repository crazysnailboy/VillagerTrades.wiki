To add a career to an existing profession, you need a profession object which includes the name of the profession, and an array of one or more career names to add.

This example adds a new career to the priest profession (the purple robed ones), named "necromancer":

    {
        profession: {
            name: "minecraft:priest"
        },
        careers: [
            "necromancer"
        ]
    }