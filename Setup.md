# Project inclusion
(Some of this is to be changed for version 1.6, if you are using a recent beta please contact me on discord and I will show you the correct way. Or of course just browse the maven repository)

There are two ways to include Ohmega with your mod build for developer testing and API usage, which are outlined below.

## Using the dedicated maven central repository (recommended)
This is by far the easiest way, and will be the most convenient, too, as it provides the sources JARs for you. It is recommended that you attempt this approach first.

In your buildscript, add the following corresponding to your target mod-loader, no extra repository entry needed (if on Forge or NeoForge):

```groovy
// Do not write the diamond brackets '<>', just replace it with the relevant value referenced inside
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
versionRange="[1.6.0-beta,1.7.0-alpha)
```

You do not strictly need the `-beta` tails, however it is recommended when your mod uses more stable API features. Technically, betas are "worth less" than releases as noted in the [Semantic Versioning documentation](https://semver.org), meaning that without them, it may still be valid for a beta version above the major component that your mod provides support for.

# Dependency requirement

## Mandatory

If your mod explicitly requires Ohmega and will crash when it is not installed, you should add an entry to your mod's metadata allowing your target mod-loader to know this, so more descriptive error messages will be thrown. The way you do this depends on your mod-loader

### Fabric

Inside of your `fabric.mod.json` add an entry for Ohmega in the `"depends"` field:
```json
"depends": {
  "ohmega": "~1.6"
}
```

### Forge and NeoForge

Inside your `mods.toml` (or `neoforge.mods.toml` for modern versions of NeoForge), add a dependency table entry:
```toml
[[dependencies.your_mod_id]]
modId="ohmega"
type="required"
versionRange="[1.6, 1.7)"
ordering="NONE"
side="BOTH"
```

## Optional

If your mod contains support for Ohmega but it is only activated when Ohmega is installed, and **will not crash** when Ohmega is not installed.

For Forge and NeoForge, you should use the same meta approach is almost entirely the same as adding a mandatory dependency, but the `type` table field should be changed to `"optional"`.

From here you must handle the rest using code through some nice mod-loader utilities. I will not get into the exact specifics this time as the Java code API for mod-loaders is more prone to changes than metadata fields. A general guide on how to do it would be to follow these general steps:

### Checking if Ohmega is installed

You should first query if Ohmega is installed, using a string literal mod ID. Do not reference any parts of Ohmega (including its static mod ID field) until you have verified that is installed and is compatible with your mod! You can do this usually with some form of `ModLoader.getMod(String)` or `ModList.getMod(String)` and checking if the return value is `null` (or an empty optional, if applicable).

### Verifying version compatibility

From here you should now verify the version range when you are targeting Fabric (handled with metadata on Forge and NeoForge). You can do this by searching the mod container for the mod's metadata and reading its version, then using the handy `VersionPredicate` class to test compatibility.