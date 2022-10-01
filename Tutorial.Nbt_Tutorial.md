# NBT Tutorial
> ❓ This page can be improved

This assumes you are familiar with what are NBT, if not you can read https://wiki.vg/NBT (TL;DR: They're data structures, similar to JSON).

All Nbt objects are under the namespace `BedrockTools.Nbt.Elements`.

# Key concepts


All Nbt Elements are derived from [NbtElement][NbtElement], so you can use this for polymorphism.

# Available

We have different types of NBTs:

## Primitives
These store a single primitive value (like int, short, float, etc.) and inherit from [NbtPrimitive&lt;T&gt;][NbtPrimitive].

This are:
 *  [NbtBye][NbtByte], stores a singed byte.
 *  [NbtShort][NbtShort], stores a singed short (Int16).
 *  [NbtInt][NbtByte], stores a singed int (Int32).
 *  [NbtLong][NbtByte], stores a singed long (Int64).
 *  [NbtFloat][NbtFloat], stores a singed float (❗ NOT FULLY IMPLEMENTED YET).
 *  [NbtFloat][NbtDouble], stores a singed double (❗ NOT FULLY IMPLEMENTED YET).

## NbtList

[]

# Examples


[NbtElement]: Nbt.Elements.NbtElement
[NbtPrimitive]: Nbt.Elements.NbtPrimitive
[NbtByte]: Nbt.Elements.NbtByte
[NbtShort]: Nbt.Elements.NbtShort
[NbtInt]: Nbt.Elements.NbtInt
[NbtLong]: Nbt.Elements.NbtLong
[NbtFloat]: Nbt.Elements.NbtFloat
[NbtDouble]: Nbt.Elements.NbtFloat
