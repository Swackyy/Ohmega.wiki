Most of what you need can be achieved through the use of the `api` package in the mod, however you may need to access other directories at times.

# Accessory Functionality
Simple, working accessories can be created through the use of overriding various methods from the `IAccessory` interface. The documentation pertaining to each method can be found in the provided sources JARs in the form of Javadocs above the method signatures

## Some other stuff

As of v1.6, the many utility methods held in the `AccessoryHelper` class have all been moved to more suitable locations, however a few are still in a generic utility class. These utilities are client-specific and are key-bind tooltip helpers, found in `OhmegaClientUtil`