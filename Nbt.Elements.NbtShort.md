# NbtShort
> [BedrockTools.Nbt.Elements.NbtShort](Nbt.Elements.NbtShort)
>
> Inherit
> >  [BedrockTools.Nbt.Elements.NbtPrimitive&lt;short&gt;](Nbt.Elements.NbtPrimitive)

```cs
public class BedrockTools.Nbt.Elements.NbtShort : BedrockTools.Nbt.Elements.NbtPrimitive<short>
```

Represents a NBT that stores a short (Int16).

## Constructors


| Definition | Description |
| ---- | ---- |
| NbtShort(short) | Receives the value to store and sets `this.Value` to it. |

## Properties

| Definition | Description |
| ---- | ---- |
| [NbtTag](Nbt.NbtTag) **Tag** | `Readonly` Returns NbtTag.TAG_Short |
| short **Value** | `Readonly` Returns the value it holds. |


## Methods

| Definition | Description |
| ---- | ---- |
| void **WriteTag**(System.IO.BinaryWriter) | Writes the Tag Type to the BinaryWriter |
| void **WriteValue**(System.IO.BinaryWriter) | Writes the data this Nbt holds to the BinaryWriter |
| string **ToString**() | Returns the SNBT representation |