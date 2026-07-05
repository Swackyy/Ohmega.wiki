To get the data on an entity, depending on the version, you need to use either:
- `AccessoryHelper#getData(LivingEntity)`
- `OhmegaDataAttachments#getData(LivingEntity)`

Both return an instance of the `AccessoryData` class, which is used to store accessory related data. This class has recently changed to accommodate for some new features but should have similar methods and will remain easy to navigate.

Most of the time you will not need to manually fetch data from an entity, however sometimes the utilities provided by the `AccessoryHelper` may not be enough and some more invasive and internal methods should be used. This class is placed in the `api/` package as although it is primarily for internal use, note has been taken that it is useful/necessary for some people.

Using certain methods may be fickle and result in strange ghosting issues or check bypasses, be sure to read through the Javadocs attached to each method in order to call them properly and safely.