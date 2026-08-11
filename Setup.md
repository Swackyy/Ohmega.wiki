# Project inclusion
There are two ways to include Ohmega with your mod build for developer testing and API usage, which are outlined below.

## Using the dedicated maven central repository (recommended)
This is by far the easiest way, and will be the most convenient, too, as it provides the sources JARs for you. It is recommended that you attempt this approach first.

In your buildscript, add the following corresponding to your target mod-loader, no extra repository entry needed (if on Forge or NeoForge)!

```groovy
// Do not write the diamond brackets '<>', just replace it with your relevant value referenced inside
dependencies {
    // Fabric (26.1, use 'modImplementation' for obfuscated versions)
    implementation "io.github.swackyy:ohmega-fabric:<mod_version>-mc<minecraft_version>"

    // Forge
    implementation "io.github.swackyy:ohmega-forge:<mod_version>-mc<minecraft_version>"

    // NeoForge
    implementation "io.github.swackyy:ohmega-neoforge:<mod_version>-mc<minecraft_version>"

    // Or if you are doing a multi-loader approach, the "common" publication may be useful
    // Common
    implementation "io.github.swackyy:ohmega-common:<mod_version>-mc<minecraft_version>"
}
```

## Using a Curse or Modrinth maven
In contrast to the method detailed above, this approach does not automatically download sources JARs, and it may look messier, however all versions of the mod are available here. This is only recommended if you are targeting an older version of Minecraft

You can find the official "tutorial" on using [a curse maven here](https://www.cursemaven.com), or if you are using a Modrinth maven, [see here](https://support.modrinth.com/en/articles/8801191-modrinth-maven)

---
# A note on dependency listing

You should define Ohmega as a dependency within your mod's metadata, which is different depending on your target mod-loader and so I won't detail that here, however one thing you should note is that when specifying its version predicate, I do not recommend that you use a wildcard or leave the upper end open. Instead, you should (generally) allow a lower bound including the current major version or lowest beta and an upper bound excluding the next major version.

Examples:
```
// For Fabric
"ohmega": "~1.6.0-beta"

// For Forge and NeoForge
versionRange="[1.6.0-beta,1.7.0-beta)
```

You do not strictly need the `-beta` tails, however it is recommended when your mod uses more stable API features. Technically, betas are "worth less" than releases as noted in the [Semantic Versioning documentation](https://semver.org), meaning that without them, it may still be valid for a beta version above the major component that your mod provides support for.