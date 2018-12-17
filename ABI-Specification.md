While AVM applications don't need to use the ABI, it is provided as a convenience for invoking methods within a specific DApp instance in a type-safe way.

Note that this description is implemented here:  [ABIEncoder](https://github.com/aionnetwork/AVM/blob/master/org.aion.avm.rt/src/org/aion/avm/api/ABIEncoder.java) and [ABIDecoder](https://github.com/aionnetwork/AVM/blob/master/org.aion.avm.rt/src/org/aion/avm/api/ABIDecoder.java) (note that these are made to be called from inside, or outside, of a DApp so the entry-points are duplicated).

## Data types

The ABI describes how method names and data types (as either method arguments or return values) are encoded.  The ABI supports the following data types (symbol shown is used in the encoding scheme to follow):

| Type  | Symbol | Array Dimensions |
|-------|--------|------------------|
| byte       | B | 1, 2             |
| boolean    | Z | 1, 2             |
| char       | C | 1, 2             |
| short      | S | 1, 2             |
| int        | I | 1, 2             |
| float      | F | 1, 2             |
| long       | L | 1, 2             |
| double     | D | 1, 2             |
| Address    | A | (none)           |
| String     | T | 1                |

## Data encoding scheme

A 1D array is described as, **[XN]**, where X is symbol of the element type and N is the number of elements of the array. For example, *[I5]* denotes an 5-element int type array.

A 2D array can be described as, **[[XM]N]**, where X is symbol of the element type, M the number of elements in a row and N the number of rows. For example, *[[D12]3]* is a 12*3 2D array of double type elements.

Note that the `String` type is directly supported. A String is described using the symbol "T" and in a similar way to an array: **[TN]** where N is the number of characters in the String. 

1D String array is described in a similar way to that of a 2D char array; **[[T]N] (m<sub>1</sub>)(m<sub>2</sub>)...(m<sub>N</sub>)** where N is the number of Strings in the array and **m<sub>x</sub>** is the number of characters of the **x<sup>th</sup>** String. Note that 2D String array is not supported.

Method invocations require a name, **arguments descriptor**, and argument data. The descriptor denotes all argument types in the contract call. It is concatenated type symbols in the argument order and then wrapped with an angle bracket "<>". The name and arguments descriptor are encoded in UTF-8, followed by the arguments values, in the same order as in the descriptor and in the raw data form, big-endian byte order.

#### Example
To send the arguments {123, -1, "hello"} of a Java method,

`public static void method(Integer i, byte b, String s)`

Encoding this via `ABIEncoder.encodeMethodArguments("method", 123, (byte)-1, "hello")` yields a result of `0x6d6574686f643c49425b54355d3e0000007bff68656c6c6f` which breaks down into the following fragments:

* `0x6d6574686f64` - UTF-8 encoding of `method` (the method name)
* `0x3c49425b54355d3e` - UTF-8 encoding of `<IB[T5]>`, the arguments descriptor
* `0x0000007b` - big-endian serialization of 4-byte integer value `123`
* `0xff` - `-1` encoded as a byte
* `0x68656c6c6f` - UTF-8 encoding of `hello`

Note that there is no need for null-termination or sizing within the data stream as the arguments descriptor encodes all of this sizing data precisely.

### Jagged Array Support
Java 2D array can be a jagged one (or so-called ragged array), that each element as a 1D array, can be of different dimensions or sizes. This is unlike the C-styled arrays that are always in a rectangular size.

**[[X]N] (m<sub>1</sub>)(m<sub>2</sub>)...(m<sub>N</sub>)**

Above descriptor is to describe a jagged array. X is the symbol of the elementary type, N the number of 1D arrays and m<sub>1</sub>, m<sub>2</sub>, ..., m<sub>N</sub> the dimension of each of the 1D array. Note that each one of them is required.