When adding new professions and careers, you'll likely want to provide additional textures for your new professions and localization for your career names. To do either of these things, you'll need to create a custom resource pack.

You can find a tutorial for making a resource pack on the [Minecraft Wiki](http://minecraft.gamepedia.com/Tutorials/Creating_a_resource_pack). The only difference between a pack for Vanilla Minecraft and a pack for this mod is that you should replace the "minecraft" folder with a folder named "vtt".

So the folder structure for your pack will look like this:

```
assets
  vtt
    lang
    textures
      entity
        villager
        zombie_villager
```

### Villager Textures

Here's the same example villager, the Tinkerer, that was included on the [[Adding Professions]] page.

This example uses two custom textures - one for the villager and one for the zombie villager.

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

For the example, we want to add a texture file called "tinkerer.png" to the "assets\vtt\textures\entity\villager" folder in our resource pack, and we want to add a texture called "zombie_tinkerer.png" to the "assets\vtt\textures\entity\zombie_villager" folder.

### Career Names

To specify the name that the player will see for the career when they open the trading GUI, we'll need to add a language file.

The Minecraft Wiki explains in more detail how language files work and what you should name them depending on which language you wish to use, but for the purposes of the example I'm going to assume we're using U.S. English, and so we're going to create a file in the "lang" folder called "en_us.lang", and enter the following:

```
entity.Villager.tinkerer=Tinkerer
```

"entity.Villager.tinkerer" is how the game will itentify our new tinkerer career. "Tinkerer" is what we want to appear in the trading GUI.
