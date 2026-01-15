# Using the dedicated maven central repository (recommended)
This is by far the easiest way, and will be the most convenient, too, as it downloads the sources JARs for you. However, not all versions of the mod are available here, as I am still busy porting. Either way, I recommend that you attempt this approach first

In your dependencies block, add the following line corresponding to your target mod-loader, no extra `repositories` block needed!

```groovy
dependencies {
    // Fabric
    modImplementation "io.github.swackyy:ohmega-fabric:<mod_version>-mc<minecraft_version>"

    // Forge
    implementation "io.github.swackyy:ohmega-forge:<mod_version>-mc<minecraft_version>"

    // NeoForge
    implementation "io.github.swackyy:ohmega-neoforge:<mod_version>-mc<minecraft_version>"

    // Or if you are doing a multi-loader approach, the "common" version may be useful
    // Common
    implementation "io.github.swackyy:ohmega-common:<mod_version>-mc<minecraft_version>"
}
```

# Using a Curse or Modrinth maven
In contrast to the method detailed above, this approach does not automatically download sources JARs, and it may look messier, however all versions of the mod are available here. This is only recommended if you are targeting an older version of Minecraft

You can find the official "tutorial" on using a curse maven [here](https://www.cursemaven.com)

OR if you are using a Modrinth maven, see [here](https://support.modrinth.com/en/articles/8801191-modrinth-maven)
---

Once you have added the mod as a dependency, you are now ready to use the API and create the accessories you envision. See [Creating your first accessory](Creating-Accessories)