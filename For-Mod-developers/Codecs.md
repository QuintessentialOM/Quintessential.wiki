## Codecs

Codecs are the main way to save and load data.<br/>
They do this by breaking it up into smaller pieces.

### Using a codec

A codec can encode or decode an object from a data format

```c#
JsonNode encoded = Codecs.PUZZLE.Encode(JsonCodecMap.Instance, puzzle);

Puzzle puzzle = Codecs.PUZZLE.Decode(JsonCodecMap.Instance, encoded);
```
Oftentimes these codecs get used by Quint to save a puzzle, a solution and many other objects.<br/>
Some [components](Components#component-serialization) can also be registered with codecs to be able to be saved and loaded.<br/>
See the provided [Practical Example](#practical-example) for a reference on this.

Currently the only available  data format is Json.

Quintessential has a list of common codecs available in `Codecs`


## Simple Codecs

|Codec|Data type|Codec|Data type|
|---|---|---|---|
|`Codecs.STRING`|string|`Codecs.INT`|int|
|`Codecs.LONG`|long|`Codecs.FLOAT`|float|
|`Codecs.DOUBLE`|double|`Codecs.BOOL`|bool|
|`Codecs.BYTE`|byte|`Codecs.ID`|Quintessential.Identifier|
|`Codecs.LIST_INT`|List\<int>|`Codecs.LIST_FLOAT`|List\<float>|
|`Codecs.LIST_STRING`|List\<string>|`Codecs.LIST_ID`|List\<Quintessential.Identifier>|
|`Codecs.VECTOR2`|Vector2|`Codecs.VECTOR3`|Vector3|
|`Codecs.INDEX2`|Index2|`Codecs.HEXINDEX`|HexIndex|
|`Codecs.HEXROT`|HexRotation|`Codecs.COLOR`|Color|
|`Codecs.MATRIX`|Matrix4|`Codecs.LIST_HEXINDEX`|List\<HexIndex>|
|`Codecs.M_LOCSTRING`|Maybe\<LocString>|`Codecs.LOCSTRING`|LocString|
|`Codecs.ATOMTYPE`|AtomType|`Codecs.PARTTYPE`|PartType|
|`Codecs.INSTRTYPE`|InstructionType|`Codecs.PERMISSIONS`|PuzzlePermissions|
|`Codecs.ATOM`|Atom|`Codecs.BOND`|Bond|
|`Codecs.MOLECULE`|Molecule|`Codecs.PART`|Part|
|`Codecs.SOLUTION`|Solution|`Codecs.PUZZLE`|Puzzle|
|`Codecs.CAMPAIGN_ITEM`|CampaignItem|`Codecs.CHAPTER`|CampaignChapter|
|`Codecs.CAMPAIGN`|Campaign|`Codecs.VOLUME`|JournalVolume|
|`Codecs.JOURNAL`|Journal|`Codecs.MOD`|Quintessential.ModMeta|
|`Codecs.VERSION`|System.Version|`Codecs.VERSIONRANGE`|Quintessential.VersionRange|
|`Codecs.RECIPE`|Quintessential.GlyphRecipe|`Codecs.ATOMTAG`|Quintessential.AtomTag|
|`Codecs.PARTTAG`|Quintessential.PartTag|

## Creating Codecs

There are multiple ways to create codecs.<br/>

### Generic Codecs

```c#
Codec<T> codecOfT;
Codec<K> codecOfK;

// For saving a list,
Codec<List<T>> LIST_T = ListCodec<T>.Create(codecOfT);

// A dictionary,
Codec<Dictionary<string, T>> DICT_T = DictCodec<T>.Create(codecOfT);

// An enum, (only if T is an enum.)
Codec<T> ENUM = EnumCodec<T>.Create();

// A dictionary with non string keys,
Codec<Dictionary<K, T>> DICT_KT = DictCodec<K, T>.Create(codecOfT,
    (K k) => k.ToString(),
    (string s) => K.FromString(s)
);

// Something with type K as T.
Codec<K> K = ConverterCodec<K, T>.Create(codecOfT,
    (K k) => k.ToT(),
    (T t) => K.FromT(t)
);

// Other advanced types:
// Serialize different objects with different codecs based on key.
CatalogueCodec<TKey, TValue>;
// A codec that dynamically chooses between a list and a dictionary format.
ListOrDictCodec<T>;
// Creating a codec for a tag of type TagT.
CodecFactory.CreateTag<TagT>;
```

### Complex Codecs

These codecs are useful for a wider variety of objects. <br/>
They are made using other codecs.

```c#

// Saves & loads an instance of MyObject.
public static readonly Codec<MyObject> MYOBJECT = Codec<MyObject>.Create(
    Codecs.ID.Seal("ObjectID", (MyObject o) => o.Id),
    Codecs.INT.Seal("SavedInt", (MyObject o) => o.GetImportantInt()),
    (id, savedInt) => new MyObject(id, savedInt)
);

```

### Primitive Codecs

Alternatively you can use primitive codecs to write directly with the mappers.<br/>
For examples see [PrimitiveCodec](https://github.com/QuintessentialOM/Quintessential/blob/master/Data/Quintessential/Serialization/PrimitiveCodec.cs).

## Practical Example

### Saving metallicity on an atom component

```c#

public class MetallicityComponent : IAtomComponent {
    public static Identifier Id => "modid:metallicity";
    Identifier IComponentBase<Atom>.Id => Id;

    // This is the metallicity value we want to be saved
    public float Metallicity;

    public MetallicityComponent(float metallicity) => Metallicity = metallicity;

    private static readonly Codec<IAtomComponent> CODEC = Codec<IAtomComponent>.Create(
        Codecs.FLOAT.Seal("Metallicity", (IAtomComponent comp) => ((MetallicityComponent)comp).Metallicity),
        (metallicity) => new MetallicityComponent(metallicity)
    );

    internal static void Register() { // Called by LoadContent.
        // Bind the codec to the component to use it when saving atoms with the component.
        patch_Atom.RegisterComponent(Id, CODEC);
    }

    // The rest of the component implementation.
}

```

### Saving & Loading a Molecule to a file

```c#

public static void SaveMolecule(string path, Molecule molecule) {
    string dir = Path.GetDirectoryName(path);
    if (!Directory.Exists(dir))
        Directory.CreateDirectory(dir);
    if (File.Exists(path))
        File.Delete(path);
    File.WriteAllText(path, Codecs.MOLECULE.Encode(JsonCodecMap.Instance, molecule).ToString());
}

public static Molecule LoadMolecule(string path) {
    if (!File.Exists(path))
        return null;
    string data = File.ReadAllText(path);
    return Codecs.MOLECULE.Decode(JsonCodecMap.Instance, JsonNode.Parse(data));
}
```
