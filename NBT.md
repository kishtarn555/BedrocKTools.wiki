NBT, (Named Binary Tag) is a tree data structure used by Minecraft for multiple purposes. 

If you are familiar with JSON then you should understand pretty easily how an NBT works. Just like JSON, NBT can be understood as a series of dictionaries and list nested to represent the data. 

You can read more about NBTs here: (https://wiki.vg/NBT). 

We represent an NBT structure using NbtElement objects that have the hierarchy through references.

# NbtTag
> BedrockTools.Nbt.NbtTag


It is a byte enum that represents the types of NBT tags available, you can read more about them in here: https://wiki.vg/NBT#Specification 

```cs
public enum NbtTag : byte {
        TAG_End = 0x00,
        TAG_Byte = 0x01,
        TAG_Short = 0x02,
        TAG_Int = 0x03,
        TAG_Long = 0x04,
        TAG_Float = 0x05,
        TAG_Double = 0x06,
        TAG_Byte_Array = 0x07,
        TAG_String = 0x08,
        TAG_List = 0x09,
        TAG_Compound = 0x0A,
        TAG_Int_Array = 0x0B,
        TAG_Long_Array = 0x0C
    }
```

# SNbtParser&lt;T&gt;
> BedrockTools.Nbt.Util.SNbtParser

It is a class that helps with the parsing from a string containing an SNBT to a NBT object.

## Generic

It is a generic class, where T must be a subclass of NBTCompoundBase, it will use this type for compound objects.

## Constructors

| Definition | Description |
| ---- | ---- |
| SNbtParse&lt;T&gt;(string)  | Creates an SNBT parser, it receives the SNBT as its argument |


## Methods
| Definition | Description |
| ---- | ---- |
| NbtElement **Parse**() | Returns the NbtElement representation of the SNBT, if the SNBT string code is incorrect, it may throw. |


# NbtElement 
> BedrockTools.Nbt.Elements.NbtElement

This is the abstract base class of all NBT Objects.

## Properties
| Name | Description |
| ---- |  ---- |
| NbtTag **Tag** | It is what type of NbtTag this object represents. It is readonly.|

## Methods
| Name | Description |
| ---- | ---- |
| void **WriteValue**(System.IO.BinaryWriter) |   Writes the uncompressed value of the NBT to the Binary Writer. |
| string **ToString**() | Returns the [sNBT](https://minecraft.fandom.com/wiki/NBT_format#SNBT_format) representation.  |

# NbtPrimitive&lt;T&gt;
> BedrockTools.Nbt.Elements.NbtPrimitive
> Inherits: BedrockTools.Nbt.NbtElement

This is the abstract base class for all primitive NBT objects, this contain a single primitive value such as a  byte, short, int, long, float, double. 


## Properties
| Name | Description |
| ---- | ---- |
| T **Value** | It is the read-only value stored by the NBT. |

## Constructors

| Name | Description |
| ---- | ---- |
| **NbtPrimitive**(T) | Creates an NbtPrimitive with the value received as argument. |

## Primitives
The following are all NbtPrimitives, all in namespace BedrockTools.Nbt.Elements:
| Name | Inheritance | Tag |
| ---- | ---- | ---- |
| NbtByte | NbtPrimitive&lt;sbyte&gt; | NbtTag.TAG_Byte |
| NbtShort | NbtPrimitive&lt;short&gt; | NbtTag.TAG_Short |
| NbtInt | NbtPrimitive&lt;int&gt; | NbtTag.TAG_Int |
| NbtLong | NbtPrimitive&lt;long&gt; | NbtTag.TAG_Long |
| NbtString | NbtPrimitive&lt;string&gt; | NbtTag.TAG_String |

Float and Double are yet to be implemented.
