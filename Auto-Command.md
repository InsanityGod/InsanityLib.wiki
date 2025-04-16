## Attributes
### [AutoCommand]
Can be applied on static methods to automatically register them as a command in game.

Properties:
* `Name` (`Method.Name` by default): The name of the command.
* `Path` (`null` by default): Path to the command to register this as a sub command of.
* `Side` (`EnumAppSide.Server` by default*): On which side this command should be registered.
* `RequiredPrivelege` (`Privilege.chat` by default): The privilege required to execute this command.
* `RequiresPlayer` (`false` by default): Whether this command can only be run by an actual player.

*This default changes if the method has `ICoreClientAPI` or `ICoreServerAPI` as a parameter (you cannot accept these both at the same time)

_Note: keep in mind that client side commands start with `.` while server side commands start with `/`_

In addition you can describe your command using code documentation ([make sure to enable this](https://github.com/InsanityGod/InsanityLib/wiki/Other-Info#documentation-file))

### [CommandParameter]
Can be applied to the parameters of an `[AutoCommand]` method to indicate that the parameter has to be provided by the Command Executor rather then the `IServiceProvider`.

Properties:
* `Source` ([`EParamSource.Caller`](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib/Enums/Auto/Commands/EParamSource.cs) by default): How the parameter should be collected. Note that this is only important for complex types (value types like string/int/float will always use [`EParamSource.Specify`](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib/Enums/Auto/Commands/EParamSource.cs))

_Note: All parameters that have to be specified manually will appear as arguments of the command._

In addition [Validation](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/validation?view=aspnetcore-7.0) can be done through [Validator Attributes](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-7.0)
## Examples
```csharp
public static class Commands
{
    /// <summary>Will give you information about the held item stack.</summary>
    /// <example>/Debug HeldItemStack</example>
    [AutoCommand(Path = "Debug")]
    public static ItemStack HeldItemStack([CommandParameter] [Required(ErrorMessage = "Not holding any item")] ItemStack heldItem) => heldItem;

    /// <summary>Will give you information about the entity you are looking at.</summary>
    /// <example>/Debug Entity</example>
    [AutoCommand(Path = "Debug")]
    public static string Entity([CommandParameter(Source = EParamSource.CallerTarget)] [Required(ErrorMessage = "Not looking at an Entity")] Entity entity) => entity.GetName();

    /// <summary>Prints a neat little message about how you think the chance of rain is like today.</summary>
    /// <example>/Forecast 25</example>
    [AutoCommand]
    public static string Forecast(ICoreAPI api, [CommandParameter] IPlayer callingPlayer, [CommandParameter] [Range(0, 100)] int chance) => string.Format(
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




