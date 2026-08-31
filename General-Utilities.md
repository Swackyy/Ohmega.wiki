Ohmega provides some extra utility that doesn't fit into any specific category. These are used internally of course, but for the purpose of making my life easier when coding the mod, and so they are publicly exposed as to make your life easier, too.

## `LazySavedValue`s

This utility is usually used for config values internally, and you may do the same if you want. The purpose of this class is to allow for lazily getting and setting a value, and storing a cached instance of the value once it has been initialised. The base class for this is `AbstractLazySavedValue<T>`, but primitive implementations are also provided to avoid boxing, and the object/generic version: `LazySavedValue<T>`

Many parts of the API may demand the need for an `IntLazySavedValue` specifically (or as a wrapped pair in `LazyPosition`), this is because it is a good way of mutating a config value without setting it and updating the config every time, saving performance for stuff like the edit UI screen. To create one for say a config value, you would do the following:
```java
new IntLazySavedValue(cfgValue::get, (value, last) -> {
    cfgValue.set(value));

    if (last) {
        cfgValue.saveConfig();
    }
}
```

The "last" lambda parameter indicates whether that serialisation call will be the last in a chain of them, this is to allow even further optimisation by reducing the amount of times we may call the heavier config saving operations.

If you need to create a non-serialising version of the class (no getter or setter), you can use `xLazySavedValue#of(x)`, which will set a default value and can still be changed, but won't call anything else, essentially making it act as a mutable "x" value.

## `OhmegaLangHelper`

This is for data generation, and provides some extra methods to create translation entries easier. Creating an instance of this class depends on your mod-loader but will be relatively the same regardless of the data generation API:
```java
// These functions aren't from any specific API and are just generic language data generators
// For a framework that provides you with some member adder function
public void addTranslations() {
    OhmegaLangHelper helper = new OhmegaLangHelper(this::add, "mod_id");
}

// For a framework that provides you with a translation adder/builder
public void addTranslations(TranslationAdder adder) {
    OhmegaLangHelper helper = new OhmegaLangHelper(adder::add, "mod_id");
}
```

This class makes adding the following translations a lot easier:
- Custom accessory types
- Item tooltips
- Key-bound item tooltips

## `Codec`s

The API also contains pre-made Codecs for:
- Colour codes, supporting integer decoding and string encoding
- Boolean array (`StreamCodec`)
- Var int array (`StreamCodec`)

These are used across various places internally but are exposed in the `api/` package as others may find them useful