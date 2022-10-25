# NbtPrimitive&lt;T&gt;
> [BedrockTools.Nbt.Elements.NbtPrimitive](Nbt.Elements.NbtPrimitive)
> > [BedrockTools.Nbt.Elements.NbtElement](Nbt.Elements.NbtElement)
>
> Implements
> > [BedrockTools.Nbt.Elements.INbtValue](Nbt.Elements.INbtValue)

```cs
public class NbtPrimitive<T>: NbtElement, INbtValue
```

Represents a Nbt that holds a primitive type, you can find a list of primitives below.

## Constructors


| Definition | Description |
| ---- | ---- |
| NbtPrimitive<T>(T) | Receives the value to store and sets `this.Value` to it. |

## Properties

| Definition | Description |
| ---- | ---- |
| [NbtTag](Nbt.NbtTag) **Tag** | `Readonly` Returns which Nbt type this object represents |
| T **Value** | `Readonly` Returns the value it holds. |


## Methods

| Definition | Description |
| ---- | ---- |
| string **ToString**() | Returns the SNBT representation |