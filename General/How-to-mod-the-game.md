[Windows](#windows) • [Linux](#linux) • [macOS](#macos)

> [!TIP]
> If you are running into issues comprehending what files go where, there is an example file structure on the [Modded OM File Structure](https://github.com/QuintessentialOM/Quintessential/wiki/Modded-OM-File-Structure) page for reference.

# Windows
1. Change to the Community Edition
    1. If you're using Steam, select Opus Magnum, click on Manage (*gear icon*)
    2. Select `Properties`
    3. Select `Game Versions & Betas`, then select `community-edition`

![select_properties.png](./General/select_properties.png)

![select_community_edition.png](./General/select_community_edition.png)

2. Copy the Opus Magnum folder to a new folder (we'll call this the *game folder*)

    If you're using Steam, right-click on Opus Magnum, then select `Manage > Browse Local Files` to open local Opus Magnum folder

![browse_local_files.png](./General/browse_local_files.png)

3. Download [MutatumSetupKit.zip](https://github.com/QuintessentialOM/OpusMutatum/releases/latest) and copy all contents to the *game folder*

4. Run `OpusMutatum.exe`

> [!WARNING]
> If Mutatum crashes on launch you don't have the .Net 10 sdk installed.<br/>
> Install it from https://dotnet.microsoft.com/en-us/download.<br/>
> Do not install the .Net 11 sdk you need the .Net 10 version.<br/>
> Be sure to pick the arm64/x86 version if you have an arm64/x86 machine! ( And not the x64 one. )<br/>

6. Download the latest version of [Quintessential](https://github.com/QuintessentialOM/Quintessential/releases/latest) (all 3 zip files) and add them to the modded/Mods folder in the *game folder*

7. Once you run `OpusMutatum.exe` the next time, the game should start with mods

    The lower left corner of the start screen should say:
>     Quintessential v0.8.0 (or later!)
>     3 mods loaded
![A modded instance of Opus Magnum with a few mods added in. ](./General/loaded_mods.png)

7. Now that you have a modded game, [add some mods](Mod-List).
    1. Download a zip file from the link. You should download the release, not the source code.
![You should download the release, not the source code.](./General/release_not_source.png)
    2. Place it into `modded\Mods` folder that has been generated
    3. Run the modded instance
10. The custom puzzles and solutions will be saved in:
    * Puzzles: `C:\Users\[YOU]\Documents\My Games\Opus Magnum\Modded\custom\`
    * Solutions: `C:\Users\[YOU]\Documents\My Games\Opus Magnum\Modded\`

# Linux

See <https://github.com/fenhl/mod-om> for automated setup. Alternatively, follow the manual instructions below.

<details>
<summary>Manual instructions</summary>

1. Install the .NET 10 SDK and runtime.
    * You can follow this guide to get .NET on Linux: [https://docs.microsoft.com/en-us/dotnet/core/install/linux](https://docs.microsoft.com/en-us/dotnet/core/install/linux)
2. You will also need `git` and `mono`. You can most likely install these using your Linux distribution's package manager.
3. Change to the Community Edition.
    1. If you're using Steam, select Opus Magnum, click on Manage (*gear icon*).
    2. Select `Properties`.
    3. Select `Game Versions & Betas`, then select `community-edition`.

![select_properties.png](./General/select_properties.png)

![select_community_edition.png](./General/select_community_edition.png)

4. While you are in the `Properties` menu, go to `Compatibility` and make sure `Force the use of a specific Steam Play compatibility tool` is unchecked.
5. Copy the Opus Magnum folder to a new folder (we'll call this the *game folder*).

    If you're using Steam, right-click on Opus Magnum, then select `Manage > Browse Local Files` to open local Opus Magnum folder

![browse_local_files.png](./General/browse_local_files.png)

6. Clone <https://github.com/QuintessentialOM/OpusMutatum> somewhere: `git clone https://github.com/QuintessentialOM/OpusMutatum`
7. In the OpusMutatum clone, run `dotnet publish -c:Debug`
8. Copy everything in the `bin/Debug/net10.0/publish` folder into the *game folder*.
9. Clone <https://github.com/QuintessentialOM/om_mappings> somewhere: `git clone https://github.com/QuintessentialOM/om_mappings`
10. Copy everything in the `intermediary` and `named` folders into the corresponding folders in `<game folder>/modded/Mappings`.
11. Download [MutatumSetupKit.zip](https://github.com/QuintessentialOM/OpusMutatum/releases/latest) and copy the `.dll` files from its `modded` folder to the `modded` folder in the *game folder*.
12. Download the latest version of [Quintessential](https://github.com/QuintessentialOM/Quintessential/releases/latest) (all 3 zip files) and add them to the `modded/Mods` folder in the *game folder*.
13. In the game folder, run `./OpusMutatum`. This will launch the modded game.

> [!WARNING]
> If Mutatum crashes on launch you don't have the .Net 10 sdk installed.<br/>
> Install it from https://dotnet.microsoft.com/en-us/download.<br/>
> Do not install the .Net 11 sdk you need the .Net 10 version.<br/>
> Be sure to pick the arm64/x86 version if you have an arm64/x86 machine! ( And not the x64 one. )<br/>

    The lower left corner of the start screen should say:
>     Quintessential v0.8.0 (or later!)
>     3 mods loaded
![A modded instance of Opus Magnum with a few mods added in. ](./General/loaded_mods.png)

14. Now that you have a modded game, [add some mods](Mod-List).
    1. Download a zip file from the link. You should download the release, not the source code.
![You should download the release, not the source code.](./General/release_not_source.png)
    2. Place it into `<game folder>/modded/Mods`
    3. Run `./OpusMutatum`
15. The custom puzzles and solutions will be saved in:
    * Puzzles: `~/.local/share/Opus Magnum/Modded/custom`
    * Solutions: `~/.local/share/Opus Magnum/Modded`

</details>

# macOS

See <https://github.com/fenhl/mod-om> for automated setup. Alternatively, follow the manual instructions below.

<details>
<summary>Manual instructions</summary>

1. Install the .NET 10 SDK and runtime, as well as `git` and `mono`.
    * You can do this using [Homebrew](https://brew.sh/): `brew install dotnet@10 git mono`
    * `git` can alternatively be installed as part of Apple's command-line tools: `xcode-select --install`
2. Change to the Community Edition.
    1. If you're using Steam, select Opus Magnum, click on Manage (*gear icon*).
    2. Select `Properties`.
    3. Select `Game Versions & Betas`, then select `community-edition`.

![select_properties.png](./General/select_properties.png)

![select_community_edition.png](./General/select_community_edition.png)

3. Copy the Opus Magnum folder to a new folder (we'll call this the *game folder*).

    If you're using Steam, right-click on Opus Magnum, then select `Manage > Browse Local Files` to open local Opus Magnum folder. This will most likely only contain `Opus Magnum.app`. You should copy the folder containing the `.app`, not the `.app` itself.

![browse_local_files.png](./General/browse_local_files.png)

4. Clone <https://github.com/QuintessentialOM/OpusMutatum> somewhere: `git clone https://github.com/QuintessentialOM/OpusMutatum`
5. In the OpusMutatum clone, run `dotnet publish -c:Debug`
6. Copy everything in the `bin/Debug/net10.0/publish` folder into the *game folder*.
7. Clone <https://github.com/QuintessentialOM/om_mappings> somewhere: `git clone https://github.com/QuintessentialOM/om_mappings`
8. Copy everything in the `intermediary` and `named` folders into the corresponding folders in `<game folder>/modded/Mappings`.
9. Download [MutatumSetupKit.zip](https://github.com/QuintessentialOM/OpusMutatum/releases/latest) and copy the `.dll` files from its `modded` folder to the `modded` folder in the *game folder*.
10. Download the latest version of [Quintessential](https://github.com/QuintessentialOM/Quintessential/releases/latest) (all 3 zip files) and add them to the `modded/Mods` folder in the *game folder*.
11. In the game folder, run `./OpusMutatum`. This will launch the modded game.

> [!WARNING]
> If Mutatum crashes on launch you don't have the .Net 10 sdk installed.<br/>
> Install it from https://dotnet.microsoft.com/en-us/download.<br/>
> Do not install the .Net 11 sdk you need the .Net 10 version.<br/>
> Be sure to pick the arm64/x86 version if you have an arm64/x86 machine! ( And not the x64 one. )<br/>

    The lower left corner of the start screen should say:
>     Quintessential v0.8.0 (or later!)
>     3 mods loaded
![A modded instance of Opus Magnum with a few mods added in. ](./General/loaded_mods.png)

12. Now that you have a modded game, [add some mods](Mod-List).
    1. Download a zip file from the link. You should download the release, not the source code.
![You should download the release, not the source code.](./General/release_not_source.png)
    2. Place it into `<game folder>/modded/Mods`
    3. Run `./OpusMutatum`
13. The custom puzzles and solutions will be saved in:
    * Puzzles: `/Users/[YOU]/Library/Application Support/Opus Magnum/Modded/custom`
    * Solutions: `/Users/[YOU]/Library/Application Support/Opus Magnum/Modded`

    The Library folder is hidden by default; you may have use Go > Go to Folder… in Finder to navigate there.

</details>
