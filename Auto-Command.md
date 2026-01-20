## Attributes
### [AutoCommand]
Can be applied on methods to automatically register them as a command in game, keep in mind that for instance methods (so not static) the instance needs to be resolve able through the service provider (see [`InsanityLibModSystem.ServiceContainer`](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib/InsanityLibModSystem.cs)).

Properties:
* `Name` (`Method.Name` by default): The name of the command.
* `Path` (`null` by default): Path to the command to register this as a sub command of.
* `Side` (`EnumAppSide.Server` by default*): On which side this command should be registered.
* `RequiredPrivelege` (`Privilege.chat` by default): The privilege required to execute this command.
* `RequiresPlayer` (`false` by default): Whether this command can only be run by an actual player.

*This default changes if the method has `ICoreClientAPI` or `ICoreServerAPI` as a parameter (you cannot accept these at the same time, unless you specify the `Side` manually)

_Note: keep in mind that client side commands start with `.` while server side commands start with `/`_

In addition you can describe your command using code documentation ([make sure to enable this](https://github.com/InsanityGod/InsanityLib/wiki/Other-Info#documentation-file))

### [CommandParameter]
Can be applied to the parameters of an `[AutoCommand]` method to manually specify how the argument should be collected, if its not present then it will decide this automatically.

Properties:
* `Source` ([`EParamProvider.ArgumentParser`](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib/Auto/Command/Argument/EParamProvider.cs) by default): How the parameter should be collected.
* `ContextualSource` ([`EContextualSource.None`](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib/Auto/Command/Argument/EContextualSource.cs) by default): Allows for parameters to be resolved contextually, __if set will override `Source` to [`EParamProvider.ContextualProvider`](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib/Auto/Command/Argument/EParamProvider.cs)__

In addition [Validation](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/validation?view=aspnetcore-7.0) can be done through [Validator Attributes](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-7.0)
## Examples
```csharp
public static class Commands
{
    /// <summary>Will give you information about the held item stack.</summary>
    /// <example>/Debug HeldItemStack</example>
    [AutoCommand(Path = "Debug")]
    public static ItemStack HeldItemStack([Required(ErrorMessage = "Not holding any item")] ItemStack heldItem) => heldItem;

    /// <summary>Will give you information about the entity you are looking at.</summary>
    /// <example>/Debug Entity</example>
    [AutoCommand(Path = "Debug")]
    public static string Entity([Required(ErrorMessage = "Not looking at an Entity")] Entity entity) => entity.GetName();

    /// <summary>Prints a neat little message about how you think the chance of rain is like today.</summary>
    /// <example>/Forecast 25</example>
    [AutoCommand]
    public static string Forecast(ICoreAPI api, [CommandParameter(ContextualSource = EContextualSource.Caller)] IPlayer callingPlayer, [Range(0, 100)] int chance = 50) => string.Format(
        ForecastText,
        callingPlayer.PlayerName,
        chance,
        api.World.Calendar.PrettyDate()
    );

    public const string ForecastText = "{0} says that there will be a {1}% chance of rain on {2}";
}
```
![image](https://github.com/user-attachments/assets/fe135b57-987b-4d6e-a656-46fad9128565)
![image](https://github.com/user-attachments/assets/9de5bc7e-70a9-41f9-9d15-e6bd01a5c1c4)
![image](https://github.com/user-attachments/assets/1c77c452-4bc8-402c-9fad-ced832d3c585)
![image](https://github.com/user-attachments/assets/e4ba64e5-4537-4e23-a49f-efc39cfb5bbc)
![image](https://github.com/user-attachments/assets/360f6460-8b79-44c2-9a4e-7d6126e3c669)
![image](https://github.com/user-attachments/assets/352a628c-a515-4b12-aea9-77524fa4057f)

# Manual Registration
Auto Commands can also be manually created for adapting them to existing methods. Keep in mind that this means you cannot add [CommandParameter] attributes to the parameters this way, so if you need more control consider creating a wrapper method instead.

## Examples
```csharp
public override void StartServerSide(ICoreServerAPI api)
{
    base.StartServerSide(api);
    
    new AutoCommand(
        AccessTools.PropertyGetter(typeof(IWorldAccessor), nameof(IWorldAccessor.DefaultSpawnPosition)), 
        nameof(IWorldAccessor.DefaultSpawnPosition)
    ).GetOrRegister(api);
}
```

<img width="905" height="126" alt="image" src="https://github.com/user-attachments/assets/ae4c7387-f4b4-48be-99f2-d7d59c3b00fe" />


