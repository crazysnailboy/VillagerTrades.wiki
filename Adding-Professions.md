To create a profession, you need a profession object which includes a name, and two texture paths - one for the villager texture and one for the zombie texture.

You also need to provide an array of one or more career names.

This example creates a villager with the name "vtt:tinkerer" and adds a single career named "tinkerer":

```
{
	profession: {
		name: "vtt:tinkerer",
		texture: "vtt:textures/entity/villager/tinkerer.png",
		zombieTexture: "vtt:textures/entity/zombie_villager/zombie_tinkerer.png"
	},
	careers: [
		"tinkerer"
	]
}
```

You can localise the villager names using language files, just as you would with a vanilla villager. This is done for each career rather than each profession, so to make our Tinerere display "Tinkerer" in the trading GUI, just add:

```
entity.Villager.tinkerer=Tinkerer
```

to a language file and include it in a resource pack.