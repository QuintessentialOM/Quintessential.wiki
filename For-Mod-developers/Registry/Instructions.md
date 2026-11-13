# Instructions

## Registering
```c#
MyModClass.Instance.AddInstructionType(InstructionType type, string id);

// Add a collection of Instructions to the selection tray.
// Instructions should be added to the 'tray' to
// be in as rectengular of a formation as possible.
QApi.AddInstructionTray(
    Dictionary<InstructionPosition, InstructionType> tray,
    bool canRelocate
);

// Add a single instruction to the selection tray,
// without placement constraints.
QApi.AddInstructionTray(
    Dictionary<InstructionPosition, InstructionType> tray,
    bool canRelocate
);

// You can add a PuzzlePermission to be able to toggle
// your part for a specific puzzle in the editor.
MyModClass.Instance.AddPuzzlePermission(string id);
```

## InstructionType fields

```c#

// The tectures of the instruction icons.
public Texture enabledTexture;
public Texture disabledTexture;

// Whether the instruction is positive.
// Does nothing on its own.
public bool isPositiveChange;
// Whether the instruction is counted to the Instructions metric.
// Default value: 'true'
public bool countsToHistogram;
// Used by vanilla to decide if a instruction is of the give type.
public bool isPeriodOverride;

// The vanilla permission requirement for the instruction.
// Should be set to 'PuzzlePermissions.None' to only check custom permissions.
public PuzzlePermissions permissionCategory;

// The custom permission requirement for the instruction.
public Predicate<HashSet<Identifier>> CustomPermissionCheck;
// Should be set to something something like:
CustomPermissionCheck = perms =>
    perms.Contains(MyModClass.Instance.GetIdentifier("id"));
// for checking a custom permission.

// The hotkey for this instruction.
// IMPORTANT! Should not be set at instruction creation.
// The correct way to set a keybind is detailed below.
public Keybinding Hotkey;

// The following fields are set by Quint and shouldn't be set by your mod.
// If you want to change them anyway do them after registering the
// InstructionType with the AddInstructionType method.

// The Id of the AtomType, default value: 'mod_id:id'
public Identifier Id;
// The name of the instruction,
// default value: 'Translate("mod_id.instructions.id")'
public LocString name;
// The description of the instruction,
// default value: 'Translate("mod_id.instructions.id.description")'
public LocString description;
// A category for the instruction.
// For modded instructions this should be set to:
// default value: 'InstructionCategory.Custom'
public InstructionCategory category;
```

## Hotkey

To add a keybind you first have to add it to your mods settings:
```c#
public class MyModSettings {
    // This Keybind is set up with the default value of 'm'. 
    [SettingsLabelKey("mod_id.settings.setting_id")]
	public Keybinding InstructionKeybind = new(SDL.SDL_GetKeyName(SDL.SDLKey.SDLK_m));
}
```
The keybind should be added to your instruction on ApplySettings in your mod class.
```c#
public override void ApplySettings() {
    MyInstruction.Hotkey = MyModSettings.Instance.InstructionKeybind;
}
```

## Related lang file fields.
These are only default values and can be changed by setting the respective fields. 
```jsonc
{
  "mod_id": {
    "instructions": {
      // Set the name and description of the mod_id:id instructions.
      "id": {
        "": "InstructionName",
        "description": "Description"
      }
    },
    "permissions": {
      // Set the name of the mod_id:id permission.
      "id": "PermissionName"
    },
    // The name of your mods permission section in the puzzle editor.
    "permission_sections": "MyMod",
    "settings": {
      // The name for the keybind setting added above.
      "setting_id": "My Instruction Keybind."
    }
  }
}
```
See [Localization](Localization) for more on the lang file.

## Instruction Execution
The Code of a cusom instruction should be handled by the<br/>
`OnInstruction` callback on the a SimState component.

See [Components](Component) for an introduction to the system.

## Examples

```c#

internal class MyModClass : QuintessentialMod, IDataMod {
    // misc. mod setup code.

    public override void LoadContent() {
        TestInstruction = new() {
            enabledTexture =
                AssetLoaderHelper.LoadTexture("textures/mod_id/test_instruction"),
            CustomPermissionCheck =
                (set) => set.Contains(GetIdentifier("test_id"))
        };
        MyModClass.Instance.AddInstructionType(TestInstruction, "test");
        MyModClass.Instance.AddPuzzlePermission("test_id");

        QApi.AddInstructionTray(new() {
            { InstructionPosition.Row1Colums1, TestInstruction }
        });
    }

    public override void ApplySettings() {
        TestInstruction.Hotkey = MyModSettings.Instance.TestInstruction;
    }
}

public class MyModSettings {
    // This Keybind is set up with the default value of 'm'. 
    [SettingsLabelKey("mod_id.settings.setting_id")]
	public Keybinding InstructionKeybind = new(SDL.SDL_GetKeyName(SDL.SDLKey.SDLK_m));
}
```