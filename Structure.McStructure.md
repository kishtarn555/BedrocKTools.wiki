# McStructure
> [BedrockTools.Structure.McStructure](Structure.McStructure)
> 
> Inherits:
> >[BedrockTools.Structure.BaseStructure](Structure.BaseStructure)
> 
> Inherits Interfaces:
> >[BedrockTools.Structure.IMcStructure](Structure.IMcStructure)

```cs
public class BedrockTools.Structure.McStructure : BedrockTools.Structure.BaseStructure
  
```

Represents a simple Minecraft Structure, useful for importing/exporting Minecraft builds across worlds.

It stores the raw block information and entity information.


## Constructors


| Definition | Description |
| ---- | ---- |
| McStructure([Dimensions][Dimensions] size) | Creates a structure with the specified dimensions with origin at (0, 0, 0). |
| McStructure([Dimensions][Dimensions] size, [IntCoords][IntCoords] origin) | Creates a structure with the specified dimensions with a specified origin. |

## Properties

| Definition | Description |
| ---- | ---- |
| [Dimensions][Dimensions] **Size** | `Readonly` Returns the structure Dimensions |
| [IntCoords][IntCoords] **Origin** | `Readonly` Returns where the structure origin is set |


## Methods

| Definition | Description |
| ---- | ---- |
| [NbtCompoundOrdered][NbtCompoundOrdered] **GetStructureAsNbt**() | Returns the NBT representation, you can read more [here](https://wiki.bedrock.dev/nbt/mcstructure.html). |


[Dimensions]: Objects.Dimensions
[IntCoords]: Objects.IntCoords
[NbtCompoundOrdered]: Nbt.Elements.NbtCompoundOrdered