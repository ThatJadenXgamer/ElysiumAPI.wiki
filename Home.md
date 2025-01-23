<p align="center">
    <img src="https://github.com/user-attachments/assets/2d41999c-fc88-4c1b-962e-6125ce5859ce" alt="Elysium" /></a>
</p>

## About
Elysium is a Library Mod for Forge 1.20.1+ which contains various utilities, built-in features and new data driven systems for both Mod-Developers and Modpack-Creators to have an easier time modifying the game

this wiki will help you with various things like setting up Elysium as a dependency and utilizing it's various APIs and data-driven features!

## Installation Guide
under `repositories` in your `build.gradle` add Modrinth Maven
```gradle
repositories {
    maven {
        url = "https://api.modrinth.com/maven"
        content {
            includeGroup("maven.modrinth")
        }
    }
}
```
now inside of your dependencies you can implement Elysium API directly from Modrinth, this also works with [CurseMaven](cursemaven.com) if you prefer it over Modrinth Maven
```gradle
dependencies {
    implementation fg.deobf("maven.modrinth:elysium-api:1.20.1-1.0.2")
}
```
lastly include Elysium API as a dependency inside your `mods.toml` file
```toml
[[dependencies.${mod_id}]]
    modId="elysium_api"
    mandatory=true
    versionRange="[1.1.0,)"
    ordering="NONE"
    side="BOTH"
```

## Java APIs
Various utils and helpers that you can call in your java classes to have an easier time modding

### Biomes
* [BiomeReplacer](https://github.com/ThatJadenXgamer/Elysium/wiki/BiomeReplacer)
* SurfaceRulesRegistry

### Other
* NonEntityHierarchicalModel
* ResourceKeyRegistryHelper

***

## Data-Driven Utilities
Elysium is packed with several datapack-driven tools to help easily modify vanilla or modded features

### Blocks
* [Use-Behaviors](https://github.com/ThatJadenXgamer/Elysium/wiki/Use‐Behaviors)
* Sound-Transformer
* ~~Properties-Transformer~~ _coming soon_
### Items
* ~~Properties-Transformer~~ _coming soon_

### Entities
* ~~Attribute-Transformer~~ _coming soon_
* ~~Sound-Transformer~~ _coming soon_
