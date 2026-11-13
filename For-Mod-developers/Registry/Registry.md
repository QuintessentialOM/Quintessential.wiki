# Registry

Most features ( new Atoms, Parts ) are added via registry.</br>
Registry is about creating the instances of the previously mentionned objects.

A well know distinction is to be made here:<br/>
Atoms and Parts are only instances of specific AtomType and PartType.<br/>
A fire Atom is one "sphere" from the simulation while the fire AtomType<br/>
is the underlying common idea behind all fire Atoms.<br/>
In the registry phase the underlying "ideas" get created when *Opus Magnum* is loaded.

## QApi

Quintessential API contains useful registry methods for this purpose.<br/>
Some of these methods can be accessed by as extension methods on your mod.
```c#
// As an example:
MyModClass.Instance.AddPartType(type, "my_part");
```
Miscellaneous features are documented here, see Atoms, Parts and Instructions for methods related to them.

```c#
// Adds a new PuzzleOption to the puzzle editor 
PuzzleOption p = ...
QApi.AddPuzzleOption(p);

// Adds a production chamber
ProductionChamber chamber = ...
bool autoCentre = false; // optional
QApi.AddProductionChamber(MyModClass.Instance, "ChamberId", chamber, autoCentre);

// Adds a prefix to an diatomic molecule based on the augmenting AtomType.
// The LocString should contain {0} that gets replaced by the Name of the other atom.
// Example:
QApi.AddMoleculeName(AtomTypes.quicksilver, Translations.WithAllLanguages("Reactive {0}"));

// Sets the name suggestion of the molecules that the given predicate returns true for.
Predicate<Molecule> moleculeChecker = ...;
LocString name = ...;
QApi.AddMoleculeName(moleculeChecker, name);

// Gets the settings for the first mod with the provided setting type.
QApi.GetSettingsByType<SettingType>();

// Calls the provided delegate each simulation cycle with the provided timing.
QApi.AddCycleEvent(new(executionType, @delegate));
QApi.AddCycleEvent(new(executionType, (Sim sim, CycleEventExecutionType executionType) => {
    ...
}));

// Adds a custom atom renderer.
// !!! Be avare that the provided Atom will be null when only the AtomType is rendered.
// You can use this method to add custom AtomType shaders.
AtomRendererDelegate @delegate;
QApi.AddCustomAtomRenderer(@delegate);

// Adds a component to Atoms created with the provided atomType.
// Note that this doesn't include the case when the atomType of
// the Atom gets replaced with a different one.
QApi.AddComponentToAtom("om:salt", (Atom created) => new MyComponent());

// Adds a component to an Atom whenever it's atomType gets replaced with the provided one.
QApi.AddComponentToAtomOnReplace("om:salt", (Atom created) => new MyComponent());

// Adds a component to Bonds create with the provided bondTypes.
QApi.AddComponentToBond(["om:prisma0", "om:prisma1", "om:prisma2"],
    (Bond bond) => new MyComponent());

// Adds a component to Parts create with the provided partType.
QApi.AddComponentToPart("om:arm", (Part created) => new MyComponent());

// Adds a component to PartSimStates create for a Parts with the provided partType.
// Note that sim might be null. ( If an empty Simulation is used to construct the SimState. )
QApi.AddComponentToSimState("om:arm", (PartSimState simState, Part part, Sim? sim) => new MyComponent());
```