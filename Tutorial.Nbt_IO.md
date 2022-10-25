# Writing NBTs

Having the Nbt in memory is good and useful, but we may also require to write them somewhere. This library offers two methods of saving the Nbt, you can write it as an SNbt using a [TextWriter](https://learn.microsoft.com/en-us/dotnet/api/system.io.textwriter?view=net-6.0), or you can write it using a [BinaryWriter](https://learn.microsoft.com/en-us/dotnet/api/system.io.binarywriter?view=net-7.0).

## Writing SNbt
To write it in it's string format to a TextWriter, you can just create an [SNbtWriter][SNbtWriter]

[SNbtWriter]: Nbt.IO.SNbtWriter