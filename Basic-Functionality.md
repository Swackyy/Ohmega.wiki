Most of what you need can be achieved through the use of the `api` package in the mod, however you may need to access other directories at times.

# Accessory Functionality
Simple, working accessories can be created through the use of overriding various methods from the `IAccessory` interface. The documentation pertaining to each method can be found in the provided sources JARs in the form of Javadocs above the method signatures

## `AccessoryHelper` utility class

Ohmega also provides a broad utility class that can be used to achieve more complicated functionality in an easy way, and provides some default implementations to certain added properties. Built-in functionality such as an "active state" can be achieved using this, however, [it is instead covered here](https://github.com/Swackyy/Ohmega/wiki/Advanced-Functionality) as an advanced topic