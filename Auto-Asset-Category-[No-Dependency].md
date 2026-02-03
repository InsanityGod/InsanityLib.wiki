# Attributes
## [AssetCategory]
Can be applied on classes to associate them with an asset category that should be automatically loaded, this will then generate a `partial OnAssetNameLoaded` method that can be used to define what to do with the loaded file.

Properties:
* `code` (Required in constructor): The path and name of the asset category.
* `SideType` (Required in constructor): Determines whether it will be used on server, client or both.
* `AffectsGameplay` (Required in constructor): Temporary solution to not change block types. Will be changed.

___Note: essentially just the arguments the `AssetCategory` class takes.___

# Examples

```csharp
[AssetCategory("transitiontypes", true, EnumAppSide.Universal)]
public class TransitionType
{
    /// <summary>
    /// The code for this transition
    /// </summary>
    [Required]
    public required AssetLocation Code { get; init; }

    /// <summary>
    /// The handler to use for the transition
    /// </summary>
    [DefaultValue("insanitylib:TransitionHandler")]
    public AssetLocation Handler { get; init; } = new("insanitylib", "TransitionHandler");

    /// <summary>
    /// Attributes for the transition handler
    /// </summary>
    [JsonConverter(typeof(JsonAttributesConverter))]
    public JsonObject? Attributes { get; init; }
}
```

```csharp
partial void OnTransitionTypeLoaded(ICoreAPI api, AssetLocation origin, TransitionType asset) => CustomTransition.ExtendedEnum.RegisterTransitionType(Mod.Logger, asset);
```

___Note: this code comes from InsanityLib itself___