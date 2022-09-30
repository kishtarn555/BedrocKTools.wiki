# NbtPrimitive&lt;T&gt;
> [BedrockTools.Nbt.Elements.NbtPrimitive](Nbt.Elements.NbtPrimitive)
> > [BedrockTools.Nbt.Elements.NbtElement](Nbt.Elements.NbtElement)

```cs
public class NbtPrimitive<T>
```

Represents a Nbt that holds a primitive type, you can find a list of primitives below.

## Constructors


| Definition | Description |
| ---- | ---- |
| NbtPrimitive<T>(T) | Receives the value to store and sets `this.Value` to it. |

## Properties

| Definition | Description |
| ---- | ---- |
| [NbtTag](Nbt_NbtTag) **Tag** | `Readonly` Returns which Nbt type this object represents |
| T **Value** | `Readonly` Returns the value it holds. |


## Methods

| Definition | Description |
| ---- | ---- |
| void **WriteTag**(System.IO.BinaryWriter) | Writes the Tag Type to the BinaryWriter |
| void **WriteValue**(System.IO.BinaryWriter) | Writes the data this Nbt holds to the BinaryWriter |
| string **ToString**() | Returns the SNBT representation |