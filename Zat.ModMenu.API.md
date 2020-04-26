This API provides functionality to interact with the mod menu.

- [Setup](#setup)
- [Mod Menu Structure](#mod-menu-structure)
  * [Supported Setting Types](#supported-setting-types)
- [Workflow](#workflow)
- [Troubleshooting](#troubleshooting)
  * [Locating Errors](#locating-errors)
  * [Common Problems](#common-problems)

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

## Supported Setting Types
As of now, the mod menu implements the following types of settings:
* **Button** (`EntryType.Button`): A simple button with a configurable label. It will trigger an update whenever it is pressed. Use it to allow users to execute functions of your mod, e.g. resetting or cleaning up stuff.
* **Slider** (`EntryType.Slider`): A numeric slider with configurable minimum, maximum, value and label. You can also set it to only allow whole numer selections. It will trigger an update when its value changes. Use it to let users configure any numeric values.
* **Select** (`EntryType.Select`): A dropdown menu with configurable options to choose from and selected index. It will trigger an update when users select an option. You can use it to allow users to choose from various options (e.g. difficulty "Very Easy", "Easy", "Normal", "Hard", "Very Hard").
* **Toggle** (`EntryType.Toggle`): A checkbox with configurable label and value. It will trigger an update it is being clicked. Use it to allow users to toggle options on and off (e.g. enable/disable your mod).
* **Color** (`EntryType.Color`): A color-picker featuring sliders for RGBA channels with configurable color value. It will trigger an update whenever a slider is being modified by users. Use it to allow users to pick a color for something (e.g. the color of visual indicators).
* **Hotkey** (`EntryType.Hotkey`): A button that listens for keypresses when being clicked. It will trigger an update whenever a new key was set by users. Use it to allow users to rebind mod-functionality (e.g. bind a toggle-key to toggle your mod on/off).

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

# Troubleshooting
So you encountered a problem using the menu. Please make sure you're using the latest files (`Zat.InterModComm.cs`, `Zat.ModMenu.API.cs`)!

## Locating Errors
The mod menu outputs errors to `output.txt` in its mod folder and this is a good place to start investigating errors. The API itself, used in your own mod, provides quite some debugging prints, too. To enable them, set the static fields `ModSettingsProxy.Helper` and `IMCPort.helper` to an instance of `KCModHelper` (obtained in `OnScriptLoad` and `PreScriptLoad`). They will then print out any errors they encounter into your local `output.txt` file in your mod's folder.

## Common Problems
These are some problems that developers encountered when working with the menu:
* **Registration failed in mod, but mod menu registered mod**: The API may respond with e.g. `The RPC timed out and was not answered in-time` or other error messages when you `OnModRegistered` callback throws an exception. Please make sure that you handle exceptions in your callbacks!
* **No settings displayed in mod menu**: Please make sure to _actually define any settings_ in your ModConfig before registering it.
* **The mod menu doesn't show**: Make sure that you actually subscribed to the mod menu in Steam Workshop and that is is enabled and running (check its `output.txt`, it will issue a line saying that it started execution). Press `O` to toggle the menu on and off.