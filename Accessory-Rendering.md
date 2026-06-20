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

## Custom models

There are two caveats in the current custom model rendering:
- One crucial thing needs to be changed in Java model definitions
- Currently *only* Java model definitions are supported (JSON is planned)

### Code definitions

To create a custom model, you must use the "Modded Entity" project type in BlockBench (this *can* be done manually but using BlockBench is usually the simplest and quickest way), and once you have completed your model, export it with `file>export>Export Java Entity`. The output class will look something like the following code block:
```java
public class CustomModel<T extends Entity> extends EntityModel<T> {
    public static final ModelLayerLocation LAYER_LOCATION = new ModelLayerLocation(new ResourceLocation("modid", "custommodel"), "main");
    private final ModelPart bb_main;

    public CustomModel(ModelPart root) {
        this.bb_main = root.getChild("bb_main");
    }

    public static LayerDefinition createBodyLayer() {
        MeshDefinition meshdefinition = new MeshDefinition();
        PartDefinition partdefinition = meshdefinition.getRoot();

        PartDefinition bb_main = partdefinition.addOrReplaceChild("bb_main", CubeListBuilder.create().texOffs(0, 0).addBox(-1.0F, -2.0F, -1.0F, 2.0F, 2.0F, 2.0F, new CubeDeformation(0.0F)), PartPose.offset(0.0F, 24.0F, 0.0F));

        return LayerDefinition.create(meshdefinition, 16, 16);
    }

    @Override
    public void setupAnim(Entity entity, float limbSwing, float limbSwingAmount, float ageInTicks, float netHeadYaw, float headPitch) {}

    @Override
    public void renderToBuffer(PoseStack poseStack, VertexConsumer vertexConsumer, int packedLight, int packedOverlay, float red, float green, float blue, float alpha) {
	    bb_main.render(poseStack, vertexConsumer, packedLight, packedOverlay, red, green, blue, alpha);
    }
}
```

We don't need most of that code and some of it must be changed (I have commented the changes I made), so here is what the class should look like after we have adapted it to work for accessory rendering:
```java
//                                    Changed this vvvvvvvvvvvvvvvvvvvvvvvvvvvvvv
public class CustomModel<T extends Entity> extends Model<LivingEntityRenderState> {
    public static final ModelLayerLocation LAYER_LOCATION = new ModelLayerLocation(new ResourceLocation("modid", "custommodel"), "main");
    // Removed a member variable here

    public CustomModel(ModelPart root) {
        // Added a super here, with the "entity_solid" render type/pipeline
        super(root, RenderTypes::entitySolid);
    }

    public static LayerDefinition createBodyLayer() {
        MeshDefinition meshdefinition = new MeshDefinition();
        PartDefinition partdefinition = meshdefinition.getRoot();

        PartDefinition bb_main = partdefinition.addOrReplaceChild("bb_main", CubeListBuilder.create()
                        .texOffs(0, 0).addBox(-1.0F, -2.0F, -1.0F, 2.0F, 2.0F, 2.0F, new CubeDeformation(0.0F)), 
                PartPose.offset(0.0F, 0.0F, 0.0F));
        //    Changed this value to 0 ^^^^
        return LayerDefinition.create(meshdefinition, 16, 16);
    }

    // Removed the last two functions here
}
```

From here we just have to reference that `createDefinition` method from somewhere in code. The way this is done depends on the mod-loader, however in the case of Forge, it does not have a built-in tool for this, so Ohmega provides one. You can use the following line of code in your client mod construction somewhere:
```java
ModelLayerRegistry.register(CustomModel.LAYER_LOCATION, CustomModel::createDefinition);
```

### JSON definitions

Once the JSON support is added, you will be able to use the "Java Block/Item" project type in BlockBench, which will require less changes to work. Once this is added, this Wiki will be updated to detail it.