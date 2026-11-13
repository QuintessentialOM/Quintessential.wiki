# Atoms

## Registering
```c#
MyModClass.Instance.AddAtomType(AtomType type, string id);
```

## AtomType fields

```c#
// Mandatory, the symbol texture for the atom
public Texture symbol;
// Mandatory, the shadow texture for the atom
public Texture shadow;

// The folowing rendering options are detailed in the section bellow.
// Note that you must choose exactly one of them ( or add a CustomRenderer )

// Default textures for an atom ( rendered like Salt, Quicksilver, ... )
// If none of the bools are set to true this texture collection must be provided.
public MatteAtomTextures matteTextures;

// Set this to true to render the atom as glassy.
public bool isGlassy;
// Textures for a glassy atom ( rendered like Fire, Air, ... )
public GlassyAtomTextures glassyTextures;

// Set this to true to render the atom as metallic.
public bool isMetallic;
// Textures for a metallic atom ( rendered like Gold, Iron, ... )
public MetallicAtomTextures metallicTextures;

// Set this to true to render the atom as prismatic.
public bool isPrismatic;
// Textures for a prismatic atom ( rendered like Quintessence )
public PrismaticAtomTextures prismaticTextures;

// The following fields are set by Quint and shouldn't be set by your mod.
// If you want to change them anyway do them after registering the
// AtomType with the AddAtomType method.

// The Id of the AtomType, default value: 'mod_id:id'
public Identifier Id;
// The name of the atom, default value: 'Translate("mod_id.atoms.id")'
public LocString name;
// The elemental name of the atom, default value: name formated with elemental prefix.
public LocString elementalName;
// The default name of the, default value: english version of name
public string defaultName;
// Internal byte based id, default value: 255
public byte byteId;
```

## Atom Texture types
All textures are mandatory for the specific type!
### MatteAtomTextures
```c#
public Texture diffuse;

public Texture shade;
```
### GlassyAtomTextures
```c#
public Texture base1;

public Texture fog;

public Texture base2;
```
### MetallicAtomTextures
```c#
public Texture diffuse;

public Texture lightramp;

public Texture rimlight;
```
### PrismaticAtomTextures
```c#
public Texture base1;
    
public Texture colors;
    
public Texture colorsMask;
    
public Texture rimlight;
```
### Custom
You can add your own custom shader and atom rendering to an AtomType with the following method:
```c#
// Adds a custom atom renderer.
// !!! Be avare that the provided Atom will be null when only the AtomType is rendered.
// You can use this method to add custom AtomType shaders.
AtomRendererDelegate @delegate;
QApi.AddCustomAtomRenderer(@delegate);
```
Here you must filter the based on the AtomType provided in the delegate.

## Related lang file fields.
These are only default values and can be changed by setting the respective fields. 
```jsonc
{
  "mod_id": {
    "atoms": {
      // Set the name of the mod_id:id atom.
      "id": "AtomName",
    },
  }
}
```
See [Localization](Localization) for more on the lang file.

## Unique Behaviour

Unique behaviour can be added to atoms with components.

Atom components can react to many events that happen with the atom, and<br/>
store data that changes based on this.<br/>
Alternatively they can store data that can be saved and loaded on an atom.

See [Components](Component) for an introduction to the system.

## Examples:
```c#

// Creating the Aether atom from UE: 
AtomType Aether = new(){
    symbol = AssetLoaderHelper.LoadTexture("textures/atoms/leppa/UnstableElements/aether_symbol"),
    shadow = AssetLoaderHelper.LoadTexture("textures/atoms/leppa/UnstableElements/aether_shadow"),
    isPrismatic = true,
    prismaticTextures = new(){
        base1 = Assets.textures.atoms.elements.quintessence_base,
        colors = AssetLoaderHelper.LoadTexture("textures/atoms/leppa/UnstableElements/aether_colors"),
        colorsMask = Assets.textures.atoms.elements.quintessence_mask,
        rimlight = Assets.textures.atoms.elements.quintessence_rimlight
    }
};
UnstableElements.Instance.AddAtomType(Aether, "aether");

```