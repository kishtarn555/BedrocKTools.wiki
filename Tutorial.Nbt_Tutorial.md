# NBT Tutorial
> ❓ This page can be improved

NBT, (Named Binary Tag) is a tree data structure used by Minecraft for multiple purposes.

If you are familiar with JSON then you should understand pretty easily how an NBT works. Just like JSON, NBT can be understood as a series of dictionaries and list nested to represent the data.

You can read more about NBTs here: (https://wiki.vg/NBT).

# Key concepts

We represent an NBT structure using [NbtElement][Nbtelement] derived objects that have the hierarchy through references.

All NBT have an [NbtTag][NbtTag] associated with them (accessible using readonly property `Tag`)

# Available NBTs

We have different types of NBTs:

## Primitives
These store a single primitive value (like int, short, float, etc.) and inherit from [NbtPrimitive&lt;T&gt;][NbtPrimitive].

This are:
 *  [NbtBye][NbtByte], stores a singed byte.
 *  [NbtShort][NbtShort], stores a singed short (Int16).
 *  [NbtInt][NbtInt], stores a singed int (Int32).
 *  [NbtLong][NbtLong], stores a singed long (Int64).
 *  [NbtString][NbtString], stores a string.
 *  [NbtFloat][NbtFloat], stores a singed float (❗ NOT FULLY IMPLEMENTED YET).
 *  [NbtFloat][NbtDouble], stores a singed double (❗ NOT FULLY IMPLEMENTED YET).

### Creating Primitives

All of these are created using a constructor that receives the value.

```cs
//Example
NbtElement nbtString = new NbtString("value");
NbtElement nbtInt = new NbtInt(10);
```

> 📓 NOTE: Nbt primitives are readonly, meaning, once created, their Value does not change.

You can also use a explicit cast
```cs
//Example
NbtElement nbtString = (NbtString) "value";
NbtElement nbtInt = (NbtInt) 10;
```

### Value

You can access the value that the Primitive NBT stores using property `Value`, but notice that this property has it's setter protected.

```cs
NbtInt x = new NbtInt(12);
Console.WriteLine(x.Value); //prints '12'.

```
## NbtList

An [NbtList][NbtList] stores a list of Nbt's, Note, all Nbts must be of the same tag type.

When creating an NbtList, you must specify the [NbtTag][NbtTag] that it will accept.


# Examples


[NbtElement]: Nbt.Elements.NbtElement
[NbtPrimitive]: Nbt.Elements.NbtPrimitive
[NbtByte]: Nbt.Elements.NbtByte
[NbtShort]: Nbt.Elements.NbtShort
[NbtInt]: Nbt.Elements.NbtInt
[NbtLong]: Nbt.Elements.NbtLong
[NbtString]: Nbt.Elements.NbtString
[NbtFloat]: Nbt.Elements.NbtFloat
[NbtDouble]: Nbt.Elements.NbtFloat
[NbtList]: Nbt.Elements.NbtList
[NbtTag]: Nbt.NbtTag

