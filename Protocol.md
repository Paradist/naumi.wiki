

***

# **[Types](https://github.com/Paradist/naumi/wiki/Protocol#types)**



|    Name   |            Size(bytes)           |                          Encodes                         |                                            Notes                                            |
|:---------:|:--------------------------------:|:--------------------------------------------------------:|:-------------------------------------------------------------------------------------------:|
|    bool   |                 1                | Either false or true                                     |                                                                                             |
|     u8    |                 1                | An integer between 0 and 255                             |                                                                                             |
|     i8    |                 1                | An integer between -128 and 127                          |                                                                                             |
|    u16    |                 2                | An integer between 0 and 65535                           |                                                                                             |
|    i16    |                 2                | An integer between -32768 and 32767                      |                                                                                             |
|    u32    |                 4                | An integer between 0 and 4294967296                      |                                                                                             |
|    i32    |                 4                | An integer between -2147483648 and 2147483647            |                                                                                             |
|    u64    |                 8                | An integer between 0 and 2^64-1                          |                                                                                             |
|    i64    |                 8                | An integer between -2^63 and 2^63-1                      |                                                                                             |
|    f32    |                 4                | A single-precision 32-bit IEEE 754 floating point number |                                                                                             |
|    f64    |                 8                | A double-precision 64-bit IEEE 754 floating point number |                                                                                             |
| String(T) |    ≥ 1 ≤ (Max(T)×4) + Size(T)    | A sequence of Unicode scalar values                      | UTF-8 string prefixed with its size in bytes as a T.  Maximum length of  Max(T) characters. |
|   [X;L]   |            L * Size(X)           | Fixed-length array                                       | The length L is known and fixed in advance.                                                 |
|   [X\|T]  | ≥ 1 ≤ (Max(T)×Size(X)) + Size(T) | Length-prefixed array                                    | The array has a prefix T, which indicates its length.                                       |                                                                                            |

***

# **[Packet](https://github.com/Paradist/naumi/wiki/Protocol#packet)**

|   Name  |   Type  |   Description  |
|:-------:|:-------:|:--------------:|
| payload |   [u8\|u8..u64]  | Packet payload |
***
