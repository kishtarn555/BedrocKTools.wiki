# NBT Tutorial
> ⚠️ This page is WIP

NBT, (Named Binary Tag) is a tree data structure used by Minecraft for multiple purposes.

If you are familiar with JSON then you should understand pretty easily how an NBT works. Just like JSON, NBT can be understood as a series of dictionaries and list nested to represent the data.

You can read more about NBTs here: (https://wiki.vg/NBT).

# Key concepts

We represent an NBT structure using [NbtElement][Nbtelement] derived objects that have the hierarchy through references.

All NBT have an [NbtTag][NbtTag] dassociated with them (accessible using readonly property `Tag`), depending on the datatype they represent.

# Available NBTs

We have different types of NBTs:

## Primitives

These store a single primitive value (like int, short, float, etc.) and inherit from [NbtPrimitive&lt;T&gt;][NbtPrimitive].


<details>
<summary><b>Show Available Primitives</b></summary>

 *  [NbtByte][NbtByte], stores a singed byte.
 *  [NbtShort][NbtShort], stores a singed short (Int16).
 *  [NbtInt][NbtInt], stores a singed int (Int32).
 *  [NbtLong][NbtLong], stores a singed long (Int64).
 *  [NbtString][NbtString], stores a string.
 *  [NbtFloat][NbtFloat], stores a singed float (❗ NOT FULLY IMPLEMENTED YET).
 *  [NbtDouble][NbtDouble], stores a singed double (❗ NOT FULLY IMPLEMENTED YET).
</details>

<details>
<summary><b>Creating Primitives</b></summary>

### Creating Primitives

All of these are created using a constructor that receives the value.

```cs
//Example
NbtElement nbtString = new NbtString("value");
NbtElement nbtInt = new NbtInt(10);
```

> 📓 NOTE: Nbt primitives are readonly, meaning, once created, their Value does not change.

You can also use a explicit cast
```cs
//Example
NbtElement nbtString = (NbtString) "value";
NbtElement nbtInt = (NbtInt) 10;
```
</details>

<details>
<summary><b>Value</b></summary>

You can access the value that the Primitive NBT stores using property `Value`, but notice that this property has it's setter protected.

```cs
NbtInt x = new NbtInt(12);
Console.WriteLine(x.Value); //prints '12'.
```
</details>

## NbtList

An [NbtList][NbtList] stores a list of Nbt's, Note, all Nbts must be of the same tag type.

When creating an NbtList, you must specify the [NbtTag][NbtTag] that it will accept. 
All items in the list must be of the specied NbtTag or it will throw an Exception.

```cs
NbtList list = new NbtList(NbtTag.TAG_Int)
```
<details>
<summary><b>IList&lt;NbtElement&gt;</b></summary>

NbtList implements IList&lt;NbtElement&gt;, meaning that you can use it as an [IList][IList].

For example:

```cs
//We can use collection initializers
NbtList list = new NbtList(NbtTag.TAG_int) {
  (NbtInt) 1,
  (NbtInt) 2,
  (NbtInt) 3
};

//We can Add elements
list.Add((NbtInt) 10);

//We can iterate through the list
foreach(NbtElement el in list) {
   Console.WriteLine(el);
}

Console.WriteLine($"Element Number 0: {list[0]}");
```
</details>

<details>
<summary><b>Static consturctos</b></summary>

NbtList provides a series of static methods to make the creation of NbtLists easier.

| Method | Returns |
| ---- | ---- |
| NbtList.Bytes() | new NbtList(NbtTag.TAG_Byte) |
| NbtList.Shorts() | new NbtList(NbtTag.TAG_Short) |
| NbtList.Ints() | new NbtList(NbtTag.TAG_Int) |
| NbtList.Longs() | new NbtList(NbtTag.TAG_Long) |
| NbtList.Strings() | new NbtList(NbtTag.TAG_String) |
| NbtList.Floats() | new NbtList(NbtTag.TAG_Float) |
| NbtList.Doubles() | new NbtList(NbtTag.TAG_Double) |
| NbtList.Lists() | new NbtList(NbtTag.TAG_List) |
| NbtList.Compound() | new NbtList(NbtTag.TAG_Compound) |
| NbtList.Empty() | new NbtList(NbtTag.TAG_End) |

</details>

<details>
<summary><b>Static param consturctos</b></summary>

NbtList provides a series of static methods that takes the values to be in the List as arguments.

They are:

* NbtList.FromBytes(param sbyte[] values)
* NbtList.FromShorts(param short[] values)
* NbtList.FromInts(param int[] values)
* NbtList.FromLongs(param long[] values)
* NbtList.FromFloats(param float[] values)
* NbtList.FromDoubles(param double[] values)
* NbtList.FromLists(param NbtList[] values)
* NbtList.FromCompounds(param NbtCompound[] values)



</details>



## NbtCompound

[NbtCompound][NbtCompound] is a dictionary of Nbts, a collection of named Nbts.

> 📓 NbtCompound is an abstract class, you'll need to use one of their derived classes, this classes have the same public members, but they have minor differences in they're behaviour. 

| Class | Description |
| ---- | ---- |
| NbtCompoundUnordered | The elements are not guaranteed to be in any particular order. |
| NbtCompoundSorted | The elements are sorted by the name. |
| NbtCompoundOrdered | The compounds keeps the insertion order. |

If you don't care about the order, it is recommended to use the Unordered version as it should the fastests. (⚠️ 
 this claim has not been benchmarked).

<details>
<summary><b>IDictionary</b></summary>

NbtCompound implements interface IDictionary&lt;string, Nbtelement&gt; so you can use it as any [IDictionary][IDictionary].

```cs
//Collection initializer
NbtCompound compound = new NbtCompoundOrdered() {
    {"value1", (NbtInt) 1},
    {"value2", (NbtShort) 2}
};

//Iterating
foreach(KeyValuePair<string, NbtElement> kvp in compound) {
    Console.write(kvp.Key);
}
```
</details>

# Examples

Creating an example NBT 
```cs
NbtCompound root = new NbtCompoundOrdered() {
  {"name", (NbtString)"NbtExample"},
  {"version", NbtList.FromInts(1,19,3,0)},
  {"nested", new NbtCompoundOrdered() {
      {"data", (NbtShort)10}
  }}
};
Console.WriteLine(root);
```
Outputs:

    {name:"NbtExample",version:[1,19,3,0],nested:{data:10s}}

[NbtElement]: Nbt.Elements.NbtElement
[NbtPrimitive]: Nbt.Elements.NbtPrimitive
[NbtByte]: Nbt.Elements.NbtByte
[NbtShort]: Nbt.Elements.NbtShort
[NbtInt]: Nbt.Elements.NbtInt
[NbtLong]: Nbt.Elements.NbtLong
[NbtString]: Nbt.Elements.NbtString
[NbtFloat]: Nbt.Elements.NbtFloat
[NbtDouble]: Nbt.Elements.NbtFloat
[NbtList]: Nbt.Elements.NbtList
[NbtCompound]: Nbt.Elements.NbtCompound
[NbtTag]: Nbt.NbtTag
[IList]: https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ilist-1?view=net-6.0
[IDictionary]: https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.idictionary-2?view=net-6.0