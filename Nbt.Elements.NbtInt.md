# NbtInt
> [BedrockTools.Nbt.Elements.NbtInt](Nbt.Elements.NbtInt)
>
> Inherit
> >  [BedrockTools.Nbt.Elements.NbtPrimitive&lt;int&gt;](Nbt.Elements.NbtPrimitive)

```cs
public class BedrockTools.Nbt.Elements.NbtInt : BedrockTools.Nbt.Elements.NbtPrimitive<int>
```

Represents a NBT that stores a int (Int32).

## Constructors


| Definition | Description |
| ---- | ---- |
| NbtByte(int) | Receives the value to store and sets `this.Value` to it. |

## Properties

| Definition | Description |
| ---- | ---- |
| [NbtTag](Nbt.NbtTag) **Tag** | `Readonly` Returns NbtTag.TAG_Int |
| sbyte **Value** | `Readonly` Returns the value it holds. |


## Methods

| Definition | Description |
| ---- | ---- |
| void **WriteTag**(System.IO.BinaryWriter) | Writes the Tag Type to the BinaryWriter |
| void **WriteValue**(System.IO.BinaryWriter) | Writes the data this Nbt holds to the BinaryWriter |
| string **ToString**() | Returns the SNBT representation |