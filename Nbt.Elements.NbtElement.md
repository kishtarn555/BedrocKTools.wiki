# NbtElement
> [BedrockTools.Nbt.Elements.NbtElement](Nbt.Elements.NbtElement)

**Abstract** class that's the base of every Nbt object.

## Properties

| Definition | Description |
| ---- | ---- |
| [NbtTag](Nbt.NbtTag) **Tag** | `Readonly` Returns which nbt type this object represents |


## Methods

| Definition | Description |
| ---- | ---- |
| void **WriteTag**([System.IO.BinaryWriter][BW]) | Writes the Tag Type to the BinaryWriter |
| void **WriteValue**([System.IO.BinaryWriter][BW]) | Writes the data this Nbt holds to the BinaryWriter |
| string **ToString**() | Returns the SNBT representation |

[BW]: https://learn.microsoft.com/en-us/dotnet/api/system.io.binarywriter?view=net-6.0