_Note: under the hood this uses the [Enum Extension Util](https://github.com/InsanityGod/InsanityLib/wiki/Enum-Extension-Util)_

## Defining a custom transition type
[Custom transition types](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib/JsonAssets/TransitionType.cs) are defined through json in the `assets/modID/transitiontypes` folder.

![image](https://github.com/user-attachments/assets/4db7b811-10e5-4b04-95b9-09028def894e)

Properties:
* `Code` : The identifier of the transition.
* `Handler` ([`'insanitylib:transitionhandler'`](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib/Handlers/TransitionHandler.cs) by default): The transition handler to use.
* `Attributes` : Like with Items and Blocks, these can be used to provide extra information.=

## Defining language keys
You can define the following language keys:
* `"MODID:transition-CODE"`
* `"MODID:transition-CODE-progression"`
* `"MODID:transition-CODE-duration-hours"`
* `"MODID:transition-CODE-duration-days"`
* `"MODID:transition-CODE-duration-years"`
* `"MODID:transition-CODE-handbook"`

See the examples for clearer insight to what these should contain.

## Defining custom transition logic
You can create custom transition logic by creating a new class that inherits from the existing [TransitionHandler](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib/Handlers/TransitionHandler.cs), overriding the parts you want to change and registering it.
```csharp
CustomTransition.RegisterHandler<MyCustomTransitionHandler>("modid:mycustomtransitionhandler");
```
_Note: If you are using the [AutoRegistryAttribute](https://github.com/InsanityGod/InsanityLib/wiki/Auto-Registry) then it will be registered automatically._
## Examples
### Custom transition Type
```json5
{
  "Code": "melt",
  "Handler": "TemperatureTransitionHandler", //Remember to add the modID (aka domain) prefix if using it from a different mod
  "Attributes": {
    "invert": true
  }
}
```

### Language keys
```json5
{
  "transition-melt": "<font color=\"burlywood\">Meltable.</font>",
  "transition-melt-progression": "<font color=\"burlywood\">Meltable.</font> {0}% melted",
  "transition-melt-duration-hours": "Will <font color=\"burlywood\">melt</font> in {p0:less than an hour|# hour|# hours}",
  "transition-melt-duration-days": "Will <font color=\"burlywood\">melt</font> in {p0:less than a day|# day|# days}",
  "transition-melt-duration-years": "Will <font color=\"burlywood\">melt</font> in {p0:less than a year|# year|# years}",
  "transition-melt-handbook": "Melts into",
}
```

### Custom transition logic
```csharp
public class TemperatureTransitionHandler : TransitionHandler
{
    public bool Invert { get; private set; }
    
    public override void LoadAttributes(JsonObject attributes)
    {
        if(attributes == null) return;
        Invert = attributes["Invert"].AsBool(Invert);
    }

    public const float DefaultFreezePoint = 0;
    public static float GetFreezingPoint(ItemSlot slot)
    {
        var attr = slot.Itemstack?.Collectible.Attributes;
        return attr != null ? attr["freezePoint"].AsFloat() : DefaultFreezePoint;
    }

    public override float GetTransitionRateMul(IWorldAccessor world, ItemSlot inSlot, float currentResult)
    {
        float multiplier = 0;

        var pos = inSlot.Inventory?.Pos ?? (inSlot.Inventory as InventoryBasePlayer)?.Player.Entity.Pos.AsBlockPos;
        if(pos == null) return multiplier;
        if (!world.BlockAccessor.IsValidPos(pos)) return multiplier;

        var freezingPoint = GetFreezingPoint(inSlot);
        var temperature = GetTemperatureAtPos(world, inSlot, pos); //This method is not relevant for the example
        var diffMult = Math.Abs(temperature - freezingPoint) / 5;

        if (Invert) return temperature >= freezingPoint ? diffMult : -diffMult;
        return temperature <= freezingPoint ? diffMult : -diffMult;
    }
}
```
_Note: This code comes from the BrainFreeze Repository (full code can be seen there)._