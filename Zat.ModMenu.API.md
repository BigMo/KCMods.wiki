This API provides functionality to interact with the mod menu.

# Setup
In order to use the API in your project, copy the files `Zat.InterModComm.cs` and `Zat.ModMenu.API` into your project. To test them, make sure you subscribed to the [ModMenu mod on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=2071244182) or else the menu will not show up (press O to toggle the menu on and off). That's all there is to it!

# Mod Menu Structure
The mod menu is a loose collection of **SettingsEntrys**. These are the individual settings you can see in the menu, containing
* a path (`<category 1>/.../<category n>/<name>`), 
* a description (an arbitrary string, can be updated at runtime)
* and a specific type (e.g. `Button`, `Slider`, etc.)

The mod menu automatically generates all UI elements and puts them into categories defined by their path. For example, a setting with a path `General\Gameplay\Difficulty` would result in generating the top-level category `General` having the category `Gameplay` inside that which in turn holds the UI element `Difficuly`.

> *Note: If a setting does not provide a category in its path, it is placed in the "Unspecified" default category.*

Mods may share settings, however if you wish to update a shared setting's UI, make sure only one mod changes it upon receiving UI updates. If multiple mods change a shared setting's UI upon receiving UI updates, the menu may indefinitely trigger UI updates due to receiving varying data about a setting from various mods.

# Workflow
Using the mod menu in your own mod is rather simple. Here's all you need to do:
1. Build a `ModConfig` using the `ModConfigBuilder`. Besides specifying basic information about your mod (name, version, author), it allows you to add settings to your config. _Important: Your mods won't show up in the menu if you didn't specify any settings!_
```csharp
var config = ModConfigBuilder.
    .Create("Minimap", "v1.3", "Zat")
    .AddToggle("Minimap/Enabled", "Whether or not to show the map\n[Hotkey: M]", "Visible", true)
    .AddSlider("Minimap/Update Interval", "Interval between minimap updates", "Every 5.00s", 1, 30, true, 5)
    .AddToggle("Minimap/Visual/Indicator", "Show/hide the rotation indicator (arrow)", "Visible", true)
    .AddSlider("Minimap/Visual/Size", "Width and height of the map in pixels", "Size: 128px", 100, 1024, true, 128)
    .AddSlider("Minimap/Visual/Position X", "Where the map is placed horizontally", "X: 0", 0, Screen.width, true, 0)
    .AddSlider("Minimap/Visual/Position Y", "Where the map is placed vertically", "Y: 0", 0, Screen.height, true, 0)
    .Build();
```
![Generated UI elements](https://i.imgur.com/wjS8fzo.png)

2. Register your `ModConfig` in the mod menu by using the `ModSettingsBootstrapper`, specifying your config, a callback for successful registration and a callback for failed registration:
```csharp
ModSettingsBootstrapper.Register(config, OnModRegistered, OnModRegistrationFailed);
```
> *Note: Mod loading happens synchroniously, however you won't have much control over the order the mods are loaded in or the time it takes to load them. ModSettingsBootstrapper will retry to register your config and even wait between retries. This process can take a few seconds so you may want to decouple your mod's logic from this.*

The first callback will receive a reference to a `ModSettingsProxy` that allows for direct interaction with the mod menu and an array of `SettingEntry`s that were loaded (in case any settings matching your config were saved earlier). In this callback you can register event listeners that are fired when certain settings are updated or when a reset was issued via UI ("Reset" button clicked):
```csharp
private void OnModRegistered(ModSettingsProxy proxy, SettingsEntry[] saved)
{
    proxy.AddSettingsChangedListener("Minimap/Visual/Size", (setting) => {
        //Executed when the size is changed via UI or other mods updating it
        setting.slider.label = $"Size: {(int)setting.slider.value}px"; //Update the slider's label in the UI
        proxy.UpdateSetting(setting, () => { /* Called when the update was successful */, (ex) => { /* Called when the update failed*/ });
    });
    proxy.AddResetIssuedListener(()=> { /* Implement Update-calls that restore default values */ });
}
```