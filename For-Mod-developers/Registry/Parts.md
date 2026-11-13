# Parts

## Registering
```c#
// Register the PartType with rendering code.
MyModClass.Instance.AddPartType(PartType type, string id, PartRendererDelegate renderer);

// Adding a part to the parts panel on the left side of the Solution editor. 

// Add a PartType to the end of the Glyphs or the Mechanisms panel.
QApi.AddPartTypeToPanel(PartType type, bool mechanism);

// Add a PartType after another.
QApi.AddPartTypeToPanel(PartType type, PartType after);

// Add a new section to the panel
// 'after' must be the english name of the section to add yours after.
// E.g.: Glyphs, Mechanisms, ...
QApi.AddPartTypeSectionToPanel(List<PartType> parts, LocString name, string after);

// You can add a PuzzlePermission to be able to toggle
// your part for a specific puzzle in the editor.
MyModClass.Instance.AddPuzzlePermission(string id);

// Binds a delegate to a part to call each cycle.
// Note that at least one Recipe must be added to the part for this to be invoked.
QApi.BindGlyphCycle(PartType partType,
    new PartCycleDelegate(executionType, @delegate)
);

// Adds a recipe to a part. See Transmutations & Recipes for more info on this.
MyModClass.Instance.AddRecipe(GlyphRecipe recipe, Identifier recipeId, Identifier partId);
// If your part doesn't use the Recipe system, but still wants to use cycle delegates
// it must register an empty Recipe by calling:
MyModClass.Instance.AddRecipe(new(), Identifier recipeId, Identifier partId);
```
More on recipes: [Transmutations & Recipes](Transmutations-&-Recipes)

## PartType fields

```c#
// The icon and the icon hover texture for the part.
// Should be set for non glyphs, but for glyphs Quint can autogenerate them.
public Texture iconTexture;
public Texture iconHoverTexture;

// The glow and the stroke texture for the part.
// Should be set for non glyphs, but for glyphs Quint can autogenerate them*.
public Texture glowTexture;
public Texture strokeTexture;
// * Quint can't yet generate stroke Textures.

// The vanilla permission requirement for the part.
// Should be set to 'PuzzlePermissions.None' to only check custom permissions.
public PuzzlePermissions permissionCategory;

// The custom permission requirement for the part.
public Predicate<HashSet<Identifier>> CustomPermissionCheck;
// Should be set to something like:
CustomPermissionCheck = perms =>
    perms.Contains(MyModClass.Instance.GetIdentifier("id"));

// The cost of the part.
public int cost;

// If true only a single part can be placed in a Solution.
public bool isUnique;
// If true the part will not be able to be moved into a different production chamber.
public bool IsForced;
// If true the part can have instructions.
public bool isProgrammable;
// Whether the part can change its length in the simulation
public bool canExtend;
// Whether the part can change its rotation in the simulation
public bool canRotateInSimulation;
// If false it stops the part from being rotated in the solution editor,
// even if it has multiple hexes. True by default.
public bool canRotateInEditor;
// Should be true if the part is a glyph.
// Mainly used to decide render order.
public bool isFullHexCover;
// Used by vanilla to decide if a part is of the give type.
public bool isGripper;
public bool isInput;
public bool isStdOutput;
public bool isRepOutput;
public bool isTrack;
public bool isConduit;
// Used to specify if a part is part of another.
public bool isSubpart;
// Can be used to mark a part as an arm even if it has no armRotations
public bool isArmLike;
// Can be used to mark a part as a wheel even if it has no attachedAtoms
public bool isWheelLike;

// Decides the placement collision layer for the part.
// Default is TopAndBottom, arms are Top, and tracks are Bottom. 
public PartTypeLayer layer;

// The hexes of a glyph.
public HexIndex[] glyphHexes;
// The rotations of the arm ( if any ).
public HexRotation[] armRotations;
// The atoms of the wheel ( if any ).
public Dictionary<HexIndex, AtomType> attachedAtoms;
// The bonders on a bonder. Detailed below. 
public BonderInfo[] bonders;

// Set it to a value to show the program index of a programmable part or hide it.
// By default it's shown for non isFullHexCover parts.
public bool? showProgramIndex;
// Add an offset for the program index.
public Vector2 programIndexOffset;

// The following fields are set by Quint and shouldn't be set by your mod.
// If you want to change them anyway, do them after registering the
// PartType with the AddPartType method.

// The Id of the PartType, default value: 'mod_id:id'
public Identifier Id;
// The name of the part, default value: 'Translate("mod_id.parts.id")'
public LocString name;
// The description of the part, default value: 'Translate("mod_id.parts.id.description")'
public LocString description;
// Set by BindGlyphCycle
public PartCycleDelegate CycleDelegate;
// Auto generated Textures for rendering.
public RenderTargetHandle generatedIconBaseRenderT;
public RenderTargetHandle generatedIconHoverRenderT;
```

## Bonders

A `BonderInfo` can be used to specify a bonder edge between two hexes.
```c#
// The two hexes of the bonder relative to the part.
public readonly HexIndex hexPos1;
public readonly HexIndex hexPos2;

// Whether this is an unbonder.
public bool isUnbond;

// The bondTypes to add/remove from molecules
public List<BondType> bondTypes;

// A tag and a list for deciding which atoms can the bonder act on.
// If none is set the bonder will be able to act on all AtomTypes.
public List<AtomType> uniqueAtoms;
public AtomTag uniqueTag;
```


## Related lang file fields.
These are only default values and can be changed by setting the respective fields. 
```jsonc
{
  "mod_id": {
    "parts": {
      // Set the name and description of the mod_id:id part.
      "id": {
        "": "PartName",
        "description": "Description"
      }
    },
    "permissions": {
      // Set the name of the mod_id:id permission.
      "id": "PermissionName"
    },
    // The name of your mods permission section in the puzzle editor.
    "permission_sections": "MyMod"
  }
}
```
See [Localization](Localization) for more on the lang file.

## Unique Behaviour

Unique behaviour can be added to parts with components.

PartSimState components are useful for storing data that can change in the simulation, <br/>
while the main purpose of Part components is handling data that changes when editing a part,<br/>
but stays the same during simulation.

See [Components](Component) for an introduction to the system.

## Examples

```c#
// Inside the Registry method:

PartType Tranquility = new() {
	cost = 40,
	isFullHexCover = true,
	glowTexture = Assets.textures.select.triple_glow,
	strokeTexture = Assets.textures.select.triple_stroke,
    iconTexture = AssetLoaderHelper.LoadTexture(
        "textures/parts/leppa/UnstableElements/tranquility"
    ),
	iconHoverTexture = AssetLoaderHelper.LoadTexture(
        "textures/parts/leppa/UnstableElements/tranquility_hovered"
    ),
	glyphHexes = new HexIndex[]{
		new(0, 0),
		new(1, 0),
		new(0, 1)
	},
	permissionCategory = PuzzlePermissions.None,
	CustomPermissionCheck =
        perms => perms.Contains(UnstableElements.Instance.GetIdentifier("tranquility"))
};
UnstableElements.Instance.AddPartType(Tranquility, "tranquility", TranquilityGlyph.Render);
QApi.AddPartTypeToPanel(Tranquility, PartTypes.triplexBonder);
UnstableElements.Instance.AddPuzzlePermission("tranquility");
QApi.BindGlyphCycle(Tranquility, new(PartCycleExecutionType.Normal, TranquilityGlyph.OnCycle));
UnstableElements.Instance.AddRecipe(new(), Tranquility.Id, Tranquility.Id);

/*
// Note that you could add a Component to a PartSimState with this PartType by doing:
QApi.AddComponentToSimState(Tranquility.Id,
    (simState, part, sim) => new MyCustomSimStateComponent()
);
// or to the Part by doing:
QApi.AddComponentToPart(Tranquility.Id,
    (simState, part, sim) => new MyCustomPartComponent()
);
// This could handle custom instructions, store data, and react to other events. 
*/

// Inside TranquilityGlyph:

public static void Render(Part part, Vector2 pos,
    SolutionEditorBase editor, PartRenderer renderer
) {
    // Render the Glyph using the PartRenderer here.
}
public static bool OnCycle(Sim sim, Part part, PartSimState simState,
    GlyphRecipe recipe, bool isCycleStart
) {
    // Do something each cycle.
}
```