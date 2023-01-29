# LiTS - Lightweight/Libre/Little Time Series Format

This repository is used to sketch some ideas for a time-series data storage format that can be implemented on microcontrollers with a few kB of RAM and less than 1 MB of flash memory.

## Assumptions

- It is very probable that the time interval between data points is similar or even constant
- Data points don't change with steep steps (delta-of-delta encoding suitable)
- The timestamp is steadily increasing
- Time series of integers can be compressed much more efficiently than float, so float variables should be stored as scaled integers if possible

## Implementation ideas

- Use [Run-length encoding (RLE)](https://en.wikipedia.org/wiki/Run-length_encoding) to consume almost no space for unchanged values
- The format should be 8-bit aligned for easier computation
- 0x00 is a break sign (used to start a new block of data)
- The data type of one time series is stored in the header or file name and does not change

Below sections describe the encoding of a new measurement for the four different identified "scenarios". The "scenario" or type is stored in the first two bits, followed by actual data depending on the type.

If a varint as mentioned below does not fit into the available bits, another byte is appended to continue the varint data. The varints are stored in the same order as in [ProtoBuf](https://protobuf.dev/programming-guides/encoding/).

The first bit determines whether the following byte(s) contain information regarding the value (1) or something else like timestamp information or number of samples (0).

### 1. Time interval constant and value unchanged (least space-consuming)

    00nnnnnn
    n: unsigned varint specifying number of subsequent same samples

RLE is used to store the number of same samples. This allows to store slowly changing values or simple boolean on/off states very efficiently. Even strings like the git commit hash of the used software can be stored as a time series, only consuming a few bytes for every "event" (change of firmware in this case).

### 2. Time interval constant, but value changed (second-least space-consuming)

Integer values are stored with delta-of-delta encoding (see Gorilla paper [1]).

    1xxxxxxx xxxxxxxx
    x: zig-zag varint containing delta-of-delta for value

Floating point variables are XOR'ed with previous value (similar to Gorilla paper) and afterwards only the non-zero bytes are stored according to below method.

    1yyyzzzz xxxxxxxx
    y: number of leading 0-bytes after XOR
    z: number of trailing 0-bytes after XOR
    x: XOR'ed payload data without 0-bytes

For UTF-8 strings the first byte(s) store the length of the string, followed by the actual string:

    1xxxxxx ssssssss
    x: unsigned varint containing length of the string
    s: actual bytes of the string

### 3. Time interval changed, but value the same

In this case we don't need to store the value, but only the changed delta-of-delta timestamp.

    010ttttt
    t: zig-zag varint containing delta-of-delta for timestamp

### 4. Both changed

This scenario allows only little compression.

Integers are stored similar to above, but with a full byte available for the first part of the varint.

    011ttttt 1xxxxxxx xxxxxxxx
    t: zig-zag varint containing delta-of-delta for timestamp

Also floats are stored similar to the method described above.

    011ttttt 1yyyzzzz xxxxxxxx
    see above

## Storage of time series metadata

The file name should end with `.lits` and contain the name of the time series.

Information about data type, scaling and time stamp resolution are stored in the file header (first few bytes of the series).

### File name conventions

`device-id/Bat_V.lits`

### Magic bytes

    4c 69 54 53 = LiTS

The magic bytes are only used for files and not if the LiTS data is wrapped in the payload of other protocols where the payload format is determined by other means.

### Header

#### Format version (byte 0)

    01

#### Time unit and resolution (byte 1)

Seconds

    0eee eeee

    e: zig-zag encoded int containing exponent of base 10

Others

    1uuu eeee

    u: unit: 000 = min, 001 = h,  010 = d,  011 = wk, 100 = m,  101 = y
    e: zig-zag encoded int containing exponent of base 10

#### Value format and resolution (byte 2)

Integers

    0eee eeee

    e: zig-zag int containing exponent of base 10

Other types

    1xxx xxxx

    x: 0 for float
       1 for UTF-8 string
       2-127 reserved

## Encoder rules

If a value with the same timestamp is received more than once, only the first value is kept and following values are discarded. (Rationale: Easier implementation than keeping the last one)

# References

[1] Gorilla: A Fast, Scalable, In-Memory Time Series Database, http://www.vldb.org/pvldb/vol8/p1816-teller.pdf
