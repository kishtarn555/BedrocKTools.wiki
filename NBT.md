NBT, (Named Binary Tag) is a tree data structure used by Minecraft for multiple purposes. 

If you are familiar with JSON then you should understand pretty easily how an NBT works. Just like JSON, NBT can be understood as a series of dictionaries and list nested to represent the data. 

You can read more about NBTs here: (https://wiki.vg/NBT). 

We represent an NBT structure using NbtElement objects that have the hierarchy through references.

# NbtTag
> BedrockTools.Nbt.NbtTag

It is a byte enum that represents the types of NBT tags available, you can read more about them in here: https://wiki.vg/NBT#Specification 

# NbtElement 
> BedrockTools.Nbt.NbtElement

This is the abstract base class of all NBT Objects.

## Properties
| Name | Data Type | Description |
| ---- | ---- | ---- |
| Tag | Readonly NbtTag | It is what type of NbtTag this object represents. |

## Methods
| Name | Description |
| ---- | ---- |
| WriteValue(System.IO.BinaryWriter) |   Writes the uncompressed value of the NBT to the Binary Writer. |
| ToString() | Returns the [sNBT](https://minecraft.fandom.com/wiki/NBT_format#SNBT_format) representation. |

# NbtPrimitive&lt;T&gt;
> BedrockTools.Nbt.NbtPrimitive
> Inherits: BedrockTools.Nbt.NbtElement

This is the abstract base class for all primitive NBT objects, this contain a single primitive value such as a  byte, short, int, long, float, double. 


## Properties
| Name | Description |
| ---- | ---- |
| Value | It is the read-only value stored by the NBT. |

## Constructors

| Name | Description |
| ---- | ---- |
| NbtPrimitive(T) | Creates an NbtPrimitive with the value received as argument. |

## Primitives
The following are all NbtPrimitives:
| Name | Inheritance | Tag |
| ---- | ---- | ---- |
| NbtByte | NbtPrimitive&lt;byte&gt; | NbtTag.TAG_Byte |
| NbtShort | NbtPrimitive&lt;short&gt; | NbtTag.TAG_Short |
| NbtInt | NbtPrimitive&lt;int&gt; | NbtTag.TAG_Int |
| NbtLong | NbtPrimitive&lt;long&gt; | NbtTag.TAG_Long |
| NbtString | NbtPrimitive&lt;byte&gt; | NbtTag.TAG_String |

Float and Double are yet to be implemented.
