# Roadmap

The objective for this library is to provide a set of tools useful for Minecraft Creators for the Bedrock Edition.

This are the objectives:

# Nbt support
This library is expected to provide full Nbt support.

## Nbt Representation in Memory.
Represent Nbt Objects in memory using objects. 

Done:
* NbtByte
* NbtShort
* NbtInt
* NbtLong
* NbtList
* NbtCompound

TODO:
* NbtFloat
* NbtDouble
* NbtIntList
* NbtLongList

## Nbt Serialization and Parsing.

Done:
* NBT to Uncompressed Binary File (little endian as per Bedrock specifications)
* NBT to SNBT (Stringify)
* Parse SNBT to NBT (Untested)

TODO:
* Read/Write NBT from Uncompressed Binary File
* 

MAYBE:
* Support NBT compression formats. (Atm I don't know if Bedrock edition even uses compressed NBT)

# McStructure support
Add support for the creation of .mcstructure files (They are uncompressed nbt)

DONE:
- [Nil]

TODO:
- Add class representation
- Add BlockEntitySupport
- Add chunkify (Split large structures in 64x384x64 structures.)

MAYBE:
- Add Entity Support


# Add Basic McPack support.

Add basic McPack support, mainly to package mcstructures. 
TODO:
- Everything

MAYBE:
- Add full support for mcstructures, (If you are looking for this, I recommend .bridge v2)



