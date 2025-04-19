Code for rendering simple GUI's based on objects.

_Note: this is still fairly W.I.P_
## Examples
```csharp
[DisplayName("Example Title")]
public class ExampleUI
{
    public string UseCase => "Simple Display & Input";

    public string DesiredItem { get; set; } = "Apples";
    public int DesiredAmount { get; set; } = 1;

    public void ShowChatMessage(ICoreClientAPI api) => api.SendChatMessage($"{api.World.Player.PlayerName} wishes he had {DesiredAmount} {DesiredItem}");
}
```


```csharp
public class GuiExampleModSystem : ModSystem
{
    public override void StartClientSide(ICoreClientAPI api)
    {
        //Create a simple hotkey to display the UI
        api.Input.RegisterHotKey("insanitylib:toggleAutoGui", "AutoGuiTest", GlKeys.Home, HotkeyType.GUIOrOtherControls);
        api.Input.GetHotKeyByCode("insanitylib:toggleAutoGui").Handler += (hotkey) => new AutoGuiDialog(api, new ExampleUI()).TryOpen();
    }
}
```

![image](https://github.com/user-attachments/assets/bd07dfa8-f1d4-4fb9-a7e7-3feff1695798)

