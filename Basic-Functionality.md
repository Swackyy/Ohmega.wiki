# Using the API
Most of what you need can be achieved through the use of the `api` package in the mod, however you may need to access other directories at times.

# Accessory Functionality
Simple, working accessories can be created through the use of overriding various methods from the `IAccessory` interface. The documentation pertaining to each method can be found in the provided sources JARs in the form of Javadocs above the method signatures

[Here is a link to the v1.5 mc1.21.11 `IAccessory` interface source code](https://github.com/Swackyy/Ohmega/blob/89af1cc05f911a74c5dfda7795b5d8a0b111ac67/loader/common/src/main/java/com/swacky/ohmega/api/IAccessory.java)

## `AccessoryHelper` utility class

This utility class can be used to achieve more complicated functionality in an easy way, and provides some default implementations to certain added properties. Built-in functionality such as an "active state" can be achieved using this, however it is instead [covered here](https://github.com/Swackyy/Ohmega/wiki/Advanced-Functionality), as an advanced topic

[Here is a link to the v1.5 mc1.21.11 `AccessoryHelper` source code](https://github.com/Swackyy/Ohmega/blob/89af1cc05f911a74c5dfda7795b5d8a0b111ac67/loader/common/src/main/java/com/swacky/ohmega/api/AccessoryHelper.java)