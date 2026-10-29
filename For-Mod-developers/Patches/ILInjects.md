## ILInjects

ILInjects are an advanced forms of patches.<br>
They directly patch the Intermediary Language code of the targeted method.<br>
Thus they are much harder to use, but allow much more precise modification of base methods.

You can target a method with an ILInject by adding the `[MonoModILInject]` attribute.
```c#
public patch_Class {

    [MonoModILInject("TargetMethod")]
    public static void PatchTargetMethod(MethodDefinition method, CustomAttribute attrib) {
        // Here goes the IL patching code.
    }
}
```
Unlike all other patches, IL patches are run by Mutatum, not the game.<br>
Thus, you must not call any other method define outside of system libraries MonoMod and MonoCecil.<br>
This includes your own methods.<br>
Aditionally you must not call IL methods from game methods since they won't be present in the modded game.

It's also recommended to get a handy tool like ILSpy or dnSpy to look around in your target method:<br>
![IL_lookaround.png](./For-Mod-developers/Patches/IL_lookaround.png)

### Looking Around

Inside the method you can make edits to the modded assembly.<br>
Firstly, you can edit the method using the `MethodDefinition`.<br>
Get the ILCursor of a method like:
```c#
ILCursor cursor = new(new ILContext(method));
```
With this cursor you can move around the IL code of the method.<br>
The following methods will move you to the next, or the previous set of instructions matching the predicates
```c#
cursor.TryGotoNext(MoveType, predicates ...);
cursor.TryGotoPrev(MoveType, predicates ...);

MoveType.After  // After the match for the predicates.
MoveType.Before // Before the match for the predicates.

#Example:
cursor.TryGotoNext(MoveType.After,
    instr => instr.MatchLdarg0(),
    instr => instr.MatchCallvirt("Sim", "GetSolution"));
```
The example will find the next place in the IL code where the `Ldarg0` instruction is followed by a `Callvirt` instruction to the `Sim::GetSolution` method,<br>
and set the cursor position after the first match.

A different way to move around is using the cursor index:
```c#
cursor.Index++; // Step forwards.
cursor.Index--; // Step backwards.
```
However, try not to use this for more than a few steps, since if other mods make edits to the same method in a runtime environment<br>
you might find the method you are editing looking drastically different from the one in your dev environment.

You can access nearby instructions to the cursor with:
```c#
cursor.Next         // The instruction following the cursor.
cursor.Prev         // The instruction preceding the cursor.
cursor.Next.Next    // The instruction following the instruction following the cursor.
...
```
Try `Console.WriteLine(cursor.Next);` and see what it outputs.

If you save an instruction you can go back to it later.
```c#
Instruction instr = cursor.Next;    // Save ther instruction after the cursor.
cursor.Index += 100;                 // Move far away.
...
cursor.Goto(instr, MoveType.Before); // Come back to before the instruction.
```

### Making Edits

You can add or remove an instruction at the current position of the cursor by calling:
```c#
cursor.Emit(OpCode, Operand);   // Emit a new Instruction with the specified opCode.

cursor.RemoveRange(n);          // Remove the following n instructions.
cursor.Remove();                // Remove the following instruction.
```

Different instructions need different operands.
* `Branch` instructions need an `Instruction` to branch to.
* `Ldarg` instructions need an `index` to determine which argument or local to push to the stack.
* `Ldloc` instructions can be made with a `VariableReference` or an `index`.
* `Ldfld` and Ldsfld, instructions need a `FieldReference` to retrieve.
* These instructions also have St... variants that store to the given argument, local, or variable.
* `Call` instructions need a `MethodReference` to call.

You can get `FieldReference`s and `MethodReference`s by stealing them from the edited method with something like:
```c#
cursor.TryGotoNext(MoveType.Before,
    instr => instr.MatchCallvirt("Molecule", "Clone"));
MethodReference clone = (MethodReference)cursor.Next.Operand;

// Or use to get the next method and move to it:
MethodReference getCurrent = null;
referenceCursor.TryGotoNext(instr => instr.MatchCall(out getCurrent));
```

Or by searching for them in the assembly:
```c#
TypeDefinition sim = MonoModRule.Modder.FindType("Sim").Resolve();
MethodDefinition runCycleGlyphs = sim.Methods.FindMethod("RunCycleGlyphs");
```

`MonoModRule.Modder.FindType` can locate any type by its full name (i.e. including namespaces), including types from your mod or the mods you depend on. Note however that if you want to want to use a method or field defined on a `patch_` class, these have already been merged with their target classes by the time `ILInject`s run, so you'll need to use the target class type, not the `patch_`.

With a `TypeReference` or `TypeDefinition` you create a new local variable:
```c#
TypeDefinition atomType = MonoModRule.Modder.FindType("AtomType").Resolve();

method.Body.Variables.Add(new VariableDefinition(atomType));
VariableDefinition newAtomVariable = method.Body.Variables[^1];
```

Adding your own methods and calling them from patches can be a useful way to avoid having to write large amounts of IL code. For example:
```c#
public patch_SomeClass {
    [MonoModILInject("TargetMethod")]
    public static void PatchTargetMethod(MethodDefinition method, CustomAttribute attrib) {
        ILCursor cursor = new(new ILContext(method));
        TypeDefinition someClass = MonoModRule.Modder.FindType("SomeClass").Resolve();
        MethodDefinition doSomething = someClass.FindMethod("yourmodid_DoSomething");
        // Put method params onto stack. this example assumes that TargetMethod is non-static and has an int parameter.
        cursor.EmitLdarg0();
        cursor.EmitLdarg1();
        cursor.EmitCall(doSomething);
        // return value of your method (if non-void) is now on the stack; do whatever else you need with it
    }
    // prefix added methods with your mod id to avoid collisions with other mods' added methods.
    private static string yourmodid_DoSomething(SomeClass instance, int someOtherParameter) {
        // do whatever you want in here
    }
}
```

To learn more about the specific opCodes visit the [Microsoft documentation](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes?view=net-11.0#fields).

### Debugging ILInjects

There are two main ways to debug ILInjects.

Firstly you could try to use the `Debugger.Break();` method.<br>
Sadly this doesn't always work and thus is kind of unreliable.

The other method is to add logging to an IL method.
```c#
Console.WriteLine("My debug message!");
MonoModRule.Modder.Log("My debug message!");    // Pick your choice; both are fine.
```
You can also add logging to predicates like:
```c#
cursor.TryGotoNext(MoveType.After,
    instr => {
        Console.WriteLine("stage 0: " instr);
        return instr.MatchLdarg0();
    },
    instr => {
        Console.WriteLine("stage 1: " instr);
        return instr.MatchCallvirt("Sim", "GetSolution");
    });
```

By using a tool like ILSpy or dnSpy, you can also investigate the resulting IL code of a method<br>
and see if there are any decompilation errors.<br>
However, the lack of errors doesn't mean that the method contains correct IL code.<br>
**Always try out the patched method in game!**