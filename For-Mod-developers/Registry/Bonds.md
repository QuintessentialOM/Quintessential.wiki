# Bonds

## Registering
```c#
// If isUnbondable is set to true,
// the bond is added to the vanilla unbonder.
MyModClass.Instance.AddBondType(BondType type, bool isUnbondable);
```

## BondType fields

```c#
// Mandatory, the Id of the bond.
// Should be set to 'mod_id:id'
public readonly Identifier Id;

// Mandatory, the textures of the bond.
// Detailed below. 
public BondTexture bondTexture;
// And unbond animation for this bond.
public Texture[] unbondAnim;

// Decides the reder order of BondTypes, lower renderPriority bonds render later.
// Default value: '0'
public readonly int renderPriority;

// The Ids of the BondTypes this BondType can or cannot overlap with.
// This is decided by overlapMode.
public HashSet<Identifier> overlapIds;
public readonly BondOverlapMode overlapMode;

// The valid distances of the bond ends.
// Generates all rotationally symetric values from the provided ones.
// Default value: '[new HexIndex(1, 0)]' + rotationally symetric values.
public HashSet<HexIndex> validDistances;
```

## BondTextures

```c#
// The texture and associated offset of the BondType
public Texture texture;
public Vector2 textureOffset;

// The normal map used for light reflections,
// use Assets.textures.black for no normal map.
public Texture normalMap;

// The bonding animation of the BondType.
public Texture[] bondAnim;
// The animation to be shown on the glyph while bonding.
public Texture[] glyphAnim;
// The sounds to be played while bonding.
public Sound bondSound;
```

## Unique Behaviour

Unique behaviour can be added to bonds with components.

Bond components ( much like Atom components ) can react to events that <br/>
happen with the bond, and store data that changes based on this.<br/>
Alternatively they can store data that can be saved and loaded on a bond.

See [Components](Component) for an introduction to the system.

## Examples:

```c#
var MyBondTextures = new BondTexture {
    texture = AssetLoaderHelper.LoadTexture(
        Path.Combine("textures", ModId, "bonds", "id")),
    normalMap = Assets.textures.black,
    bondAnim = BondTextures.standard.bondAnim,
    glyphAnim = BondTextures.standard.glyphAnim,
    bondSound = BondTextures.standard.bondSound,
    textureOffset = new Vector2(1, 0),
};
MyModClass.Instance.AddBondType(new BondType(
    MyModClass.Instance.GetIdentifier("id"),
    MyBondTextures,
    BondTypes.standard.unbondAnim,
    [],
    0,
    BondOverlapMode.OnlyListed,
    [new HexIndex(-1, 2)]
), false);
```