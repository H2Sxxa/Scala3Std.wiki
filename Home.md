Welcome to the Scala3Std wiki!

# What's Scala3Std?

Scala3Std is a Universal Minecraft Forge Scala 3 Runtime Provider.

Scala3Std compat for most main version of Fabric/Forge/NeoForge, if you want to support a loader or a version, just issue here or pull request!

## Why Scala3Std should declare as a Mod

Declare as a Mod is easier to depend and when user missing Scala3Std, the ModLoader will tell user what is user required.

# How it works?

Scala3Std use shadow plugin rename `scala` to `scala3` to build a fat jar and avoid conflicting to scala used in forge.

Currently, Scala3Std is using `scala-library:2.13.15` and `scala3-library_3:3.5.1`.
