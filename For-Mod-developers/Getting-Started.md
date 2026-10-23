## Mod Structure
A Quintessential mod is a folder or zip file containing any number of textures and assets, possibly compiled code, and a `modMeta.jsonc` file.

The `modMeta.jsonc` file must be in the mod's root (i.e. directly inside the folder or zip file), and contains the mod's ID, version number, URL to a GitHub page, path to a dll file, and optionally a list of dependencies.

A file could look like this:

```jsonc
{
  "mod_id": "test_mod",
  "version": "1.2.0",
  "mod_page_url": "https://github.com/JohnDoe/TestMod",
  "dll": "TestMod.dll",
  "authors": ["John Doe"],
  "icon": "",
  "mappings": "", // should be left empty, auto set by Mutatum
  "dependencies": {
    "quintessential_core": "[0.7.0,0.8)]"
  },
  "conflicts": []
}
```

The mod's ID must consist of only lowercase letters, numbers, and underscores, i.e. it must match the following regex: `[a-z0-9_]+`

The version number should follow semantic versioning: `major.minor.patch`, where the patch number changes on bugfix releases, and the major version changes on releases that break existing saves and other mods that depend on this one.

The URL should lead to the mod's github page.<br>
`dll` and `icon` are relative paths from the mod's root to a dll file and an image.<br>
Code modding is detailed later.

All dependencies must be present and in the specified version range. Mods will always be loaded after their dependencies.<br>
Conflicts are mods that shouldn't be present with the given mod. If conflicting mods are present, Mutatum will fail to load.

## Adding and Replacing Textures
To include textures, create a `Content` folder in your mod's root. Any textures there will override vanilla textures if they have the same name and path. Other assets, like audio or text, can't be overridden yet.<br>
It's recommended to add your textures to `Content/textures/my_modid`. 

## Code Modding
To create a code mod, clone the [TemplateMod](https://github.com/QuintessentialOM/TemplateMod).<br>
Create a copy of the modded game in the TestEnvironment folder.<br>
Move the `tasks.txt` file into the game folder. (See [The Tasks System](The-Tasks-System) for more information.)

> [!IMPORTANT]
> It's advised not to use the same game copy to develop multiple mods.<br>
> Among many things, this increases restart times, since unneeded mods<br>
> need to be merged into the game, and also makes tasks.txt less readable.

Change the paths to point to your project, by replacing `D:\C#_projects\TemplateMod` with the path to yours.<br>
Uncomment the following section to version the `tasks.txt` file: ( Change the path here too. )
```
# CopyTasksPath:
# D:\C#_projects\TemplateMod
```
Replace `TemplateModFolderName` with your mod's folder name, and `template_modid` with your mod's ID.

Find the `modMeta.jsonc` file and replace the modid, version, dll, and other fields here too.<br>
Rename the slnx file and change the reference in its contents from `TemplateMod` to your dll name. ( This will also be your project name. )<br>
Proceed similarly with the csproj file; be sure to replace the path here too.

Next, go to `Properties/launchSettings.json` and replace the paths with paths to your Mutatum and game folder.<br>
Finally, rename the remaining folders, and the C# file from `TemplateMod`.

Open the solution in your IDE and rename the C# class and namespace too. ( This will be your mod class. )

### Mod Settings

You can add settings to your mod, which can be accessed in the Mods menu and persist between loads. Create a class for storing your settings, with a public field for each setting. Set the `Settings` field to an instance of your settings type, and override `SettingsType` to return the settings type.

Boolean fields appear as checkboxes, and `SettingsButton` fields appear as clickable buttons. To set the label for the field manually, assign the `SettingsLabel` attribute to the field. (Button fields, and anything else you don't want serialized, should be assigned `JsonIgnore`.)

Settings are loaded just before `PostLoad`, and `ApplySettings` is called whenever (non-button) settings are loaded or modified.

Example:
```csharp
public class ModClass : QuintessentialMod, IDataMod {
    public static ModClass Instance { get; }
    
    public override string ModId => "my_modid";

    public override void Load() {
        Settings = new TestSettings();
    }
    
    // ...
    
    public override Type SettingsType => typeof(MySettings);
    
    public class MySettings {

        [SettingsLabel("Look Henly, I'm a checkbox!")]
        public bool MyCheckbox = false;

        [JsonIgnore]
        [SettingsLabel("Click me!")]
        public SettingsButton Button = () => Logger.Log("I've been clicked!");
    }
}
```
### Quintessential Mod
When you make a class that inherits from QuintessentialMod, six methods must be defined (but may be empty).
<!--&emsp;&emsp;&emsp;&emsp;&ensp;&nbsp;[How to mod the game](How-to-mod-the-game)<br>-->
- Load:&emsp;&ensp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;Use the log function for a sanity check.
- LoadContent:&emsp;&emsp;&emsp;&emsp;&emsp;Add your atoms, glyphs, etc.
- LoadCompatContent:&emsp;&ensp;Add content that might edit the content of another mod.
- FinaliseContent
- PostLoad:&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp;&hairsp;Called after the game's initial loading.
- Unload

Some other methods are also called automatically, but are optional.
- ApplySettings:&emsp;&emsp;&emsp;&emsp;&ensp;Handle custom settings.

Here's an example of a simple mod:
```csharp
using Quintessential;

namespace Foo;

public class Foo : QuintessentialMod, IDataMod {
    public static Foo Instance { get; }
    public override string ModId => "foo_id";

    public override void Load() {
        Quintessential.Logger.Log("Hello, World!");
    }

    public override void LoadContent() { }
    public override void LoadCompatContent() { }
    public override void FinaliseContent() { }

    public override void PostLoad() { }
	public override void Unload() { }
}
```

## Packaging for Distribution
When running Mutatum, your mod should be auto packaged into the `TestEnvironment/_builds` folder.<br>
This is done by the [export](The-Tasks-System#export) task. **All** files in the `Mod/MyMod` folder will be put into the generated zip file.