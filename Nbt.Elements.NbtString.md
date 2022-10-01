# NbtString
> [BedrockTools.Nbt.Elements.NbtString](Nbt.Elements.NbtString)
>
> Inherit
> >  [BedrockTools.Nbt.Elements.NbtPrimitive&lt;string&gt;](Nbt.Elements.NbtPrimitive)

```cs
public class BedrockTools.Nbt.Elements.NbtString : BedrockTools.Nbt.Elements.NbtPrimitive<string>
```

Represents a NBT that stores a  string.

## Constructors


| Definition | Description |
| ---- | ---- |
| NbtString(string) | Receives the value to store and sets `this.Value` to it. |

## Properties

| Definition | Description |
| ---- | ---- |
| [NbtTag](Nbt.NbtTag) **Tag** | `Readonly` Returns NbtTag.TAG_String |
| string **Value** | `Readonly` Returns the value it holds. |


## Methods

| Definition | Description |
| ---- | ---- |
| void **WriteTag**(System.IO.BinaryWriter) | Writes the Tag Type to the BinaryWriter |
| void **WriteValue**(System.IO.BinaryWriter) | Writes the data this Nbt holds to the BinaryWriter |
| string **ToString**() | Returns the SNBT representation |

## Casts

| Explicit Casts | Description |
| ---- | ---- |
| (NbtString)string | Converts a string to an NbtString |
