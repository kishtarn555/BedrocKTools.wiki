# NbtLong
> [BedrockTools.Nbt.Elements.NbtLong](Nbt.Elements.NbtLong)
>
> Inherit
> >  [BedrockTools.Nbt.Elements.NbtPrimitive&lt;long&gt;](Nbt.Elements.NbtPrimitive)

```cs
public class BedrockTools.Nbt.Elements.NbtLong : BedrockTools.Nbt.Elements.NbtPrimitive<long>
```

Represents a NBT that stores a long (Int64).

## Constructors


| Definition | Description |
| ---- | ---- |
| NbtByte(long) | Receives the value to store and sets `this.Value` to it. |

## Properties

| Definition | Description |
| ---- | ---- |
| [NbtTag](Nbt.NbtTag) **Tag** | `Readonly` Returns NbtTag.TAG_Long |
| sbyte **Value** | `Readonly` Returns the value it holds. |


## Methods

| Definition | Description |
| ---- | ---- |
| void **WriteTag**(System.IO.BinaryWriter) | Writes the Tag Type to the BinaryWriter |
| void **WriteValue**(System.IO.BinaryWriter) | Writes the data this Nbt holds to the BinaryWriter |
| string **ToString**() | Returns the SNBT representation |