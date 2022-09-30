# NbtByte
> [BedrockTools.Nbt.Elements.NbtByte](Nbt.Elements.NbtByte)
>
> Inherit
> >  [BedrockTools.Nbt.Elements.NbtPrimitive&lt;sbyte&gt;](Nbt.Elements.NbtPrimitive)

```cs
public class BedrockTools.Nbt.Elements.NbtByte : BedrockTools.Nbt.Elements.NbtPrimitive<sbyte>
```

Represents a NBT that stores a signed byte.

## Constructors


| Definition | Description |
| ---- | ---- |
| NbtByte(sbyte) | Receives the value to store and sets `this.Value` to it. |

## Properties

| Definition | Description |
| ---- | ---- |
| [NbtTag](Nbt_NbtTag) **Tag** | `Readonly` Returns NbtTag.TAG_Byte |
| sbyte **Value** | `Readonly` Returns the value it holds. |


## Methods

| Definition | Description |
| ---- | ---- |
| void **WriteTag**(System.IO.BinaryWriter) | Writes the Tag Type to the BinaryWriter |
| void **WriteValue**(System.IO.BinaryWriter) | Writes the data this Nbt holds to the BinaryWriter |
| string **ToString**() | Returns the SNBT representation |