## Basic Transmutations

There are two main ways to add transmutations.<br/>
The simpler and preferred one is using tags. 

Here are the transmutations supporting tags:

|Transmutation|Tag|Effect|
|---|---|---|
|Calcification|`om:calcifiable`|Added atoms will be able to be calcified into salt.|
|Duplication|`om:duplicatable`|Added atoms will be able to be duplicated from salt.|
|Projection|`om:$successor_proj`|Added atoms will be able to be projected with quicksilver into the mapped atom.|
|Rejection|`om:$predecessor`|Added atoms will be able to be rejected into the mapped atom and quicksilver.|
|Purification|`om:$successor_purif`|Two copies of the atom will be able to be purified into the mapped atom.|
|Division|`om:$division_upper`|Added atoms will be divided into the mapped atom.|
|Division|`om:$division_lower`|Added atoms will be divided into the mapped atom.|
|Proliferation|`om:proliferatable`|Added atoms will be able to be proliferated from quicksilver.|
|Disposal|`om:indisposable`|Added atoms will **not** be able to be disposed of.|

## Using recipes

Recipes are a much more general way of adding transmutations.<br/>
They support a wider array of glyphs, custom conditions, and molecule inputs & outputs.

All vanilla glyphs are reimplemented using [recipes](https://github.com/QuintessentialOM/Quintessential/blob/master/Data/Quintessential/Internal/VanillaRecipes.cs) for compatibility.<br/>
See [Examples](#examples) for advanced capabilities.

A recipe must apply checks to the provided context, return false if the given situation is found infeasible. <br/>
Otherwise it should set `sim.RecipeInputs` and `sim.RecipeOutputs` and return true.

## Adding recipes

Recipes can be registered as follows:
```c#
public override void LoadContent() {
    MyModClass.Instance.AddRecipe(new GlyphRecipe(MyRecipe), "my_modid:recipe_id", "modid:part");
}

public static bool MyRecipe(Sim sim, Part part) {
    // Recipe code here.
}
```

### Simple checks:

Here is a less than comprehensive list of possible checks. 

#### Atoms:
```c#
// Getting the atom relative to the part.
sim.GetAtomReference(part, new HexIndex(0, 0), false, out var atomReference);

// Getting a possibly wheel atom relative to the part.
// Note: atomReference.atom will be null for wheel atoms.
sim.GetAtomReference(part, new HexIndex(1, 0), true, out var atomReference2);

// Checking if an atom exists relative to the part.
sim.HasAtomAt(part, new HexIndex(0, 1), false);

// Checking if the atom is contained in a tag.
AtomTag.AtomTags["modid:tagid"].HasAtom(rejected);

// Checking if the atom is contained in a table tag.
AtomTag.AtomTags["modid:$tagid"].HasAtom(rejected, out var mapped);
```

#### Parts:
```c#
// Get all parts relative to part.
sim.GetPartsAt(part, new HexIndex(0, 1), out var parts);

// Get all parts relative to part with the provided id.
sim.GetPartsAt(part, new HexIndex(0, 1), "modid:part_id", out var parts);

// Get all parts relative to part that are in the provided tag.
sim.GetPartsAt(part, new HexIndex(0, 1), PartTag.PartTags["modid:tagid"], out var parts);
// There are also 2 filter by predicate methods.

// Enumerable versions of all of the above
sim.GetPartsAt(part, [new HexIndex(0, 1), new HexIndex(1, 0)], out var parts);

// True if the simulation has a part with the provided id.
sim.HasPart("modid:part_id");
// + 2 filter by predicate methods.
```

Misc.:
```c#
// You can get the solution.
sim.GetSolution();

// The puzzle.
sim.GetSolution().GetPuzzle();

// Custom permissions.
sim.GetSolution().GetPuzzle().CustomPermissions;

// The SimState of the part.
sim.simulationDict[part];
```

## Examples

### Basic Projection
```c#
// This registering the recipe 
public static void Register() { // Called on LoadContent.
    this.AddRecipe(new GlyphRecipe(QuintCalcification), "example:quint_calcification", "om:calcification");
}
// This is the vanilla projection recipe
public static bool BasicProjection(patch_Sim sim, Part part) {
    // Get the projected atom
    if (!sim.GetAtomReference(part, new HexIndex(1, 0), false, out var projected) ||
    // Get the mapped atom ( the result of the transmutation )
        !AtomTag.AtomTags["om:$successor_proj"].HasAtom(projected, out var result) ||
    // Get the consumed quicksilver
        !sim.GetAtomReference(part, new HexIndex(0, 0), false, out var consumed) ||
    // Check for atom types & other.
        consumed.isHeldByArm || consumed.inMultiAtomMolecule || consumed.atomType != AtomTypes.quicksilver) return false;

    // Set the outputs.
    sim.RecipeInputs.Add(new HexIndex(1, 0), (patch_AtomReference)(object)projected);
    sim.RecipeInputs.Add(new HexIndex(0, 0), (patch_AtomReference)(object)consumed);
    sim.RecipeOutputs.Add(new HexIndex(0, 0), (patch_AtomType)(object)AtomTypes.GetByID(result.Value));
    return true;
}
```

### Quint Calcification

![quint_calcification.gif](./For_Mod_developers/quint_calcification.gif)

```c#
public static void Register() { // Called on LoadContent.
    this.AddRecipe(new GlyphRecipe(QuintCalcification), "example:quint_calcification", "om:calcification");
}

public static bool QuintCalcification(Sim sim, Part part){
    // Getting the central non wheel atom and checking for a quintessence.
    if (!sim.GetAtomReference(part, new HexIndex(0, 0), false, out var calcified) ||
        calcified.atomType != AtomTypes.quintessence) return false;

    // collecting the atoms from nearby positions.
    var cardinals = new AtomReference[6];
    sim.GetAtomReference(part, new HexIndex(0, 1), false, out cardinals[0]);
    sim.GetAtomReference(part, new HexIndex(1, 0), false, out cardinals[1]);
    sim.GetAtomReference(part, new HexIndex(1, -1), false, out cardinals[2]);
    sim.GetAtomReference(part, new HexIndex(0, -1), false, out cardinals[3]);
    sim.GetAtomReference(part, new HexIndex(-1, 0), false, out cardinals[4]);
    sim.GetAtomReference(part, new HexIndex(-1, 1), false, out cardinals[5]);
    // Checking if at least one of each cardinal is found among them. 
    if (!cardinals.Any(atom => atom != null && atom.atomType == AtomTypes.fire) ||
        !cardinals.Any(atom => atom != null && atom.atomType == AtomTypes.water) ||
        !cardinals.Any(atom => atom != null && atom.atomType == AtomTypes.earth) ||
        !cardinals.Any(atom => atom != null && atom.atomType == AtomTypes.air)) return false;

    // Set salt as the output.
    sim.RecipeInputs.Add(new HexIndex(0, 0), (patch_AtomReference)(object)calcified);
    sim.RecipeOutputs.Add(new HexIndex(0, 0), (patch_AtomType)(object)AtomTypes.salt);
    return true;
}

```

### Momentum rejection

![momentum_rejection.gif](./For_Mod_developers/momentum_rejection.gif)

```c#
public static void Register() { // Called on LoadContent.
    this.AddRecipe(new GlyphRecipe(MomentumRejection), "example:momentum_rejection", "om:rejection");
}


public static bool MomentumRejection(Sim sim, Part part){
    // Getting the central non wheel atom and checking for a mors.
    if (!sim.GetAtomReference(part, new HexIndex(0, 0), false, out var rejected) ||
        rejected.atomType != AtomTypes.mors ||
    // Checking if the output position is empty.
        sim.HasAtomAt(part, new HexIndex(1, 0), false)) return false;

    // Checking for an arm "above" the glyph
    bool movingPart = sim.GetPartsAt(part, new HexIndex(0, 1), PartTag.PartTags["om:arm"], out var parts) && parts.Count == 1;
    // Check if the arm is moving parallel to the glyph
    movingPart = movingPart && (parts[0].Value.deltaPosition == new HexIndex(1, 0).Rotated(part.GetRotation()));
    if (!movingPart) {
        // Same check but for the arm "below" the part
        movingPart = sim.GetPartsAt(part, new HexIndex(1, -1), PartTag.PartTags["om:arm"], out parts) && parts.Count == 1;
        movingPart = movingPart && (parts[0].Value.deltaPosition == new HexIndex(1, 0).Rotated(part.GetRotation()));
        if (!movingPart) return false;
    }

    // Set salts as the output.
    sim.RecipeInputs.Add(new HexIndex(0, 0), (patch_AtomReference)(object)rejected);
    sim.RecipeOutputs.Add(new HexIndex(0, 0), (patch_AtomType)(object)AtomTypes.salt);
    sim.RecipeOutputs.Add(new HexIndex(1, 0), (patch_AtomType)(object)AtomTypes.salt);
    return true;
}
```