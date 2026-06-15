# Registering and creating a renderer

First step in creating a renderable accessory is to register a renderer for your item. To do this, you just have to call one method after items have been registered (can be done in the client main class on Fabric, in client setup events for Forge and NeoForge)

```java
// Register the renderer for any living entity may have it equipped,
// you can use "registerHumanoid" if you want it to only apply to entities with humanoid models if you wish
AccessoryRenderers.registerLiving(MyItems.MY_ITEM, MyItemRenderer::new);
```

Next is to create the `MyItemRenderer` class, which is also fairly simple. Its constructor will need to take in a `EntityRendererProvider.Context` for that register method's factory. An example is shown below:

```java
public class MyItemRenderer implements ILivingAccessoryRenderer {
    public MyItemRenderer(EntityRendererProvider.Context context) {
        // You may initialise some fields in here to be used across each render submission, or keep it blank
    }

    @Override
    public void submit(@NonNull LivingRenderContext context) {
        // Check for invisibility, not done automatically as it may not always be wanted
        if (!context.state.isInvisible) {
            // From here you can use any vanilla functions to render as you wish,
            // with the provided `AccessoryRenderContext` supplying you with many relevant variables and helper methods
        }
    }
}
```

There is of course more advanced rendering which can be achieved however with most of it just being leveraging the vanilla rendering infrastructure, only the basics are shown here which are relevant to Ohmega.