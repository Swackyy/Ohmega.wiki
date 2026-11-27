Ohmega exposes entrypoints for the `CLIENT`, `COMMON` and `SERVER` logical sides, and of two different categories for each. These entrypoints should *only* be used when you are depending on Ohmega using an **optional** dependency. The exact way of adding an entrypoint depends on your mod-loader, however many of the steps are the same.

First, you must create a class and have it implement the `IOhmegaEntrypoint` interface, overriding the required method, of which you will place your Ohmega code in. This entrypoint will only be invoked if you are on the correct logical side (specifying this will be explained in more detail below) and Ohmega is present. From here, the implementation differs slightly on your mod-loader:

## Fabric
For Fabric, you can simply use its built-in entrypoint management system inside of your `fabric.mod.json` file. The names of the possible entrypoints that Ohmega exposes are as follows:
- `ohmega-client`
- `ohmega-common`
- `ohmega-server`

> [!NOTE]
> Each entrypoint listed above technically also has a second variant, where the names have been appended with `-unsafe`, you should not be using these -- they are for internal Ohmega use only for compat integration

## Forge and NeoForge
Unlike Fabric, these loaders do not support custom entrypoint specification. Instead, you must use the [Java SPI](https://docs.oracle.com/javase/tutorial/sound/SPI-intro.html)). The service provider name is equivalent to the `IOhmegaEntrypoint` class name, being `com.swacky.ohmega.api.common.IOhmegaEntrypoint`. This allows you to specify entrypoint classes in a way similar to Fabric, however the entrypoint class itself needs an additional modification as to specify the logical side that your entrypoint targets. To specify it, you must simply annotate your entrypoint class with `@OhmegaEntrypoint`, and inside specify the `LogicalSide` to target.

> [!NOTE]
> The Forge and NeoForge versions do not contain the unsafe variants of the entrypoints mentioned above due to the nature of how Ohmega handles compat for them

## Example
Just because why not, I have included an example entrypoint snippet below:

```java
@OhmegaEntrypoint(LogicalSide.COMMON)
public class ExampleMain {
    @Override
    public void invoke(@NonNull Function<String, Boolean> modLoaded) {
        if (modLoaded.apply("example") {
            System.out.println("Hello, world!);
        }
    }
}
```