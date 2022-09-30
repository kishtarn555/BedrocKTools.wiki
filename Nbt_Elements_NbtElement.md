# NbtElement
> [BedrockTools.Nbt.Elements.NbtElement](Nbt_Elements_NbtElement)

**Abstract** class that's the base of every Nbt object.

## Properties

| Definition | Description |
| ---- | ---- |
| [NbtTag](Nbt_NbtTag) **Tag** | `Readonly` Returns which nbt type this object represents |


## Methods

| Definition | Description |
| ---- | ---- |
| void **WriteTag**(System.IO.BinaryWriter) | Writes the Tag Type to the BinaryWriter |
| void **WriteValue**(System.IO.BinaryWriter) | Writes the data this Nbt holds to the BinaryWriter |
| string **ToString**() | Returns the SNBT representation |