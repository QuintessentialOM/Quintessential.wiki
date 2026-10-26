# The Component System
Components are objects that can be attached to a component holder.<br/>
By default Quintessential turns the followng objects into component holders:
* Atom
* Bond
* Molecule
* PartSimState
* Sim
* Part
* Solution
* Puzzle

Components can be used for various purposes:
* Storing data on a holder.
* Saving & loading data for a holder.
* Reacting to events and callbacks that happen on the holder.

## Accessing Components

To create a component, you have to implement the component interface of the given holder.<br/>
i.e.: `IAtomComponent`, `ISimStateComponent`, ...

All components must implement the following methods and properties:
```c#
public class MyComponent : IPartComponent {
    // The Identifier of the component
    public Identifier Id => "modid:my_component";

    public void OnBind(Part self) {
        // Called when the component is added to a holder.
    }

    public void OnUnbind(Part self) {
        // Called when the component is removed from a holder.
    }
}
// Note! Instead of Part the holders type will be used with other component interfaces. 
```
The rest of the interface methods are component specific.

> [!IMPORTANT]
> Each component is unique, meaning that no components with the same Id can be added to the same holder.

After this the component can be added to the holder:
```c#
Part p = new();
// Adds a component or throws if one with the same Id is already present.
p.AddComponent(new MyComponent());

// Adds a component or does nothing if one is already present.
p.AddComponentSafe("modid:my_component", () => new MyComponent());

// Retrieves the component with the provided Id or throws if it isn't present.
p.GetComponent("modid:my_component");

// Returns true if the holder has a component with the provided Id.
p.HasComponent("modid:my_component");

// Removes the component with the provided Id if present
p.RemoveComponent("modid:my_component");

// Returns true and the component if the holder has a component with the provided Id.
p.TryGetComponent("modid:my_component", out IPartComponent myComponent);
```

## Component Serialization

If the holder has the `RegisterComponent` method, it should be called somewhere in the Content phase.<br/>
Here you can provide a Codec for your component to be serialized with.
```c#
static readonly Codec<IPartComponent> CODEC = Codec<IPartComponent>.Create(...);
// In LoadContent:
Part.RegisterComponent("modid:my_component", MyComponent.CODEC);
```
The following holders support component serialization:
* Atom
* Bond
* Molecule
* Part
* Solution
* Puzzle

See [Codecs](Codecs) for a more in depth guide.

## Events & Callbacks

Molecules have events in addition to the interface methods, these are:
* OnAddBond
* OnRemoveAtom
* OnAddAtom
* OnRemoveBond
* OnReplaceAtom

You can access these events from Molecule, Atom, and Bond components.

> [!WARNING]
> Do not forget to unsubscribe from the event once the component gets separated from the Molecule.

## Examples

### Shaking Tin
```c#
// Makes all tin atoms shake for a few cycles after being moved for the first time.
public class ShakingTinComponent : IAtomComponent {
    static Random Random = new(854845);
    public static readonly Identifier Id = "modid:shaking_tin";
    Identifier IComponentBase<Atom>.Id => Id;
    public int Timer = 10;
    public bool Active = false;
    public Atom self = null;

    public void OnBind(Atom self, Molecule arg1) => this.self = self;
    public void OnReplace(AtomType newType) => self.RemoveComponent(Id);
    public void OnUnbind(Atom self, Molecule arg1) => this.self = null;

    public CycleEvent.CycleEventExecutionType CallbackType => CycleEvent.CycleEventExecutionType.First;
    public void OnCycleCallback(Sim sim, CycleEvent.CycleEventExecutionType executionType) {
        if (Active) {
            if (Timer == 0) self.RemoveComponent(Id);
            Timer--;
        }
    }
    void IAtomComponent.OnRender(Action doRender, ref AtomType type, ref Vector2 translation,
        ref float scaleMultiplier, ref float opacityMultiplier, ref float height,
        ref float shadowStrength, ref float shadowOffset, ref float shadowAngle,
        Texture shadow, Texture overlayEffect, bool isOutputRender, SolutionEditorBase solutionEditor)
    {
        if (Active) {
            translation += new Vector2(Random.GetFloat(-1, 2), Random.GetFloat(-1, 2));
        }
        doRender();
    }

    public void OnRemoveFromMolecule(Molecule molecule, HexIndex hexPos) =>
        molecule.OnTranslate -= Molecule_OnTranslate;
    public void OnAddToMolecule(Molecule molecule, HexIndex hexPos) =>
        molecule.OnTranslate += Molecule_OnTranslate;
    private void Molecule_OnTranslate(HexIndex translation) => Active = true;

    public static void Register() { // Called in LoadContent();
        QApi.AddComponentToAtom("om:tin", atom => new ShakingTinComponent());
        QApi.AddComponentToAtomOnReplace("om:tin", (atom, type) => new ShakingTinComponent() { Active = true });
    }

    public void OnClone(ref Atom cloned) { }
}
```

![shaking_tin.gif](./For-Mod-developers/shaking_tin.gif)


### Colored Part
```c#
// Adds a color field that is saved & loaded with the part
public class ColoredPart(Color color) : IPartComponent {
    public readonly Color partColor = color;

    public Identifier Id => "modid:colored_part";

    public void OnClone(ref Part cloned, Solution solution) =>
        cloned.AddComponent(new ColoredPart(partColor));

    public static readonly Codec<IPartComponent> CODEC = Codec<IPartComponent>.Create(
        Codecs.COLOR.Seal("Color", (IPartComponent component) => (component as ColoredPart).partColor),
        (color) => new ColoredPart(color)
    );
    public static void Register() { // Called in LoadContent();
        Part.RegisterComponent("modid:colored_part", CODEC);
    }

    public void OnBind(Part self) { }
    public void OnUnbind(Part self) { }
    public void OnReset() { }
}
```