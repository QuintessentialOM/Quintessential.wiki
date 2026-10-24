Below is a file tree structure that your OM game files should look like after you mod your instance:

```
GAME_DIR
├── Content
│ └── ...
├── lib
│ └── ...
├── lib64
│ └── ...
├── modded
│ ├── Mappings
│ │ │ // mappings here
│ │ ├── intermediary
│ │ │ ├── mappings_ce_20260704_korean_add7a82a-dc67-416e-ba39-ff49b45023f2.json
│ │ │ ├── mappings_ce_20260709_russianJournal_b0fd9f76-3f2e-4d18-ba84-ba7de0602de3.json
│ │ │ ├── mappings_ce_20260729_04836ee6-c5e6-4e6f-a0ff-6dcf7917f32f.json
│ │ │ ├── mappings_ce_20261015_c99eda46-17c9-4e00-abcd-6fd03767be59.json
│ │ │ └── mappings_previous_20220118_75448b8e-809e-4c2d-afa4-5951362c63c5.json
│ │ └── named
│ │     ├── auxiliary
│ │     │ ├── asset_mappings_ce_0.1.0.txt
│ │     │ ├── render_mappings_ce_0.1.0.txt
│ │     │ └── render_mappings_previous_0.1.0.txt.txt
│ │     ├── mappings_ce_0.1.0.txt
│ │     └── mappings_previous_0.1.0.txt
│ ├── Mods
│ │ │ //mods go in here
│ │ ├── QuintessentialCore_0.8.1.zip
│ │ ├── QuintessentialData_0.8.1.zip
│ │ └── QuintessentialUI_0.8.1.zip
│ │ // .dll files from MutatumSetupKit are below
│ ├── Mono.Cecil.dll
│ ├── MonoMod.Backports.dll
│ ├── MonoMod.ILHelpers.dll
│ ├── MonoMod.Patcher.dll
│ ├── MonoMod.Utils.dll
│ └── YamlDotNet.dll
├── PackedContent
│ └── ...
│   // files from `dotnet publish -c:Debug` step are located somewhere below...
├── I18N.dll
├── I18N.West.dll
├── LICENSE.txt
├── Lightning
├── Lightning.bin.x86
├── Lightning.bin.x86_64
├── Lightning.exe
├── Lightning.exe.config
├── Mono.Cecil.dll        //Found one!
├── Mono.Cecil.Mdb.dll
├── Mono.Cecil.Pdb.dll
├── Mono.Cecil.Rocks.dll
├── monoconfig
├── monomachineconfig
├── MonoMod.Backports.dll
├── MonoMod.ILHelpers.dll
├── MonoMod.Patcher.dll
├── MonoMod.Utils.dll
├── Mono.Posix.dll
├── Mono.Security.dll
├── mscorlib.dll
├── OpusMutatum
├── OpusMutatum.deps.json
├── OpusMutatum.dll
├── OpusMutatum.pdb
├── OpusMutatum.runtimeconfig.json
├── Steamworks.NET.dll
├── System.Configuration.dll
├── System.Core.dll
├── System.Data.dll
├── System.dll
├── System.Drawing.dll
├── System.IO.Compression.dll
├── System.IO.Compression.FileSystem.dll
├── System.Security.dll
├── System.Speech.dll
├── System.Web.dll
├── System.Web.Extensions.dll
├── System.Web.Http.dll
├── System.Web.Services.dll
└── System.Xml.dll
```