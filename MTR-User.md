[MTskR](https://github.com/ryanpeng69/mtskr) is based on [MTR 4.0.0](https://modrinth.com/mod/minecraft-transit-railway), if you are already playing MTR, it will be easy for you to play MTskR.

## Loader Differences:

MTR is a mod, it must be ran on mod loaders like [Forge](https://files.minecraftforge.net/), [Fabric](https://fabricmc.net/), and [NeoForge](https://neoforged.net/). In contrast, MTskR is ran by the plugin [Skript](https://github.com/SkriptLang/Skript), which is ran by a plugin based server like [PaperMC](https://papermc.io/downloads/paper).

## Feature Differences:

1. MTskR puts all depots&stations features into sidings&platforms.

2. For technical issues, we can not let players walk on trains, players have seats instead.

3. MTskR is made for resource pack free server, so we don't use `.obj`, we use `.yml` to store data of the model, see [Creating Models](https://github.com/ryanpeng69/mtskr/wiki/Creating-Models).

4. We have arrival signs, but you need to select a platform for it. There's no auto detect.

5. You can configure the speed and limits to fit your performance and preference in `config.yml`.

6. We don't use a `Railway Dashboard`, we just use commands and dialogs. Dialogs are for editing a specific thing, they are often opened by using the `brush` or blocks.

7. For technique issues, we don't allow having a multiple models for a siding, we can't connect multiple trains.

8. We haven't make signal connectors, so trains may bump into each other.