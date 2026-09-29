# LiTS - Lightweight/Libre/Little Time Series Format

This specification describes a time-series data storage format that can be implemented on microcontrollers with a few kB of RAM and less than 1 MB of flash memory.

### Assumptions

- It is very probable that the time interval between data points is similar or even constant
- Data points don't change with steep steps (delta-of-delta encoding suitable)
- The timestamp is steadily increasing
- Time series of integers can be compressed much more efficiently than float, so float variables should be stored as scaled integers if possible

### Concepts

- Use [Run-length encoding (RLE)](https://en.wikipedia.org/wiki/Run-length_encoding) to consume almost no space for unchanged values
- The format should be 8-bit aligned for easier computation
- 0x00 is a break sign (used to end a block of data)
- The data type of one time series is stored in the header or file name and does not change

## Specification

The time-series data is divided into individual blocks. Each block has its own header describing the data format. If stored in a file, each block has an own checksum, allowing to restore partial data from a corrupted file if some of the blocks are invalid.

The block size can be chosen during compression of the data depending on available memory, latency and reliability requirements. A block size of around 1 KiB seems feasible for many use cases. Larger block sizes increase the overall compression, whereas smaller block size allows to recover more data from corrupted files. If LiTS data is directly sent over a network connection, one block should ideally fit into one message (e.g. a single CoAP packet). For live data with slow sampling rate it may be preferable to use smaller block sizes so that it does not take too long to fill up and send out one block of data.

### Block header

The block header consists of four bytes:

     7 6 5 4 3 2 1 0 7 6 5 4 3 2 1 0 7 6 5 4 3 2 1 0 7 6 5 4 3 2 1 0
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
    | Ver | TimeUnit|A|  TimeZone   |R|I| ValueFmt  | Flags         |
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

    A: Absolute time (if set, see below for timezone)
    TimeZone: UTC offset
     - Bit 6 (1 bit): Sign (0 = minus, 1 = plus)
     - Bits 2–5 (4 bits): Hour component (0 to 14 fits perfectly inside 4 bits, max 15)
     - Bits 0–1 (2 bits): Minute component (00 = :00, 01 = :15, 10 = :30, 11 = :45)
    R: Reserved

    Flags: extend header e.g. with time series name and unit (if not stored in filename) or device ID

#### Format version (Ver)

The version of this specification is 1 (encoded as 0b001).

#### Time format (TimeUnit and A bit)

The unit of the timestamps is encoded in a 5-bit unsigned integer value:

    0x00: seconds
    0x01: 10^-1 seconds
    0x02: 10^-2 seconds
    0x03: 10^-3 seconds (milliseconds)
     ...
    0x19: 10^-25 seconds
    0x1A: min
    0x1B: hour
    0x1C: day
    0x1D: week
    0x1E: month
    0x1F: year

If the timestamp is an absolute value starting from the Unix epoch (1 January 1970, 00:00 UTC), the bit `A` (for absolute) has to be set. Otherwise the time is considered a relative value, starting at the beginning of a measurement.

#### Value format and resolution

The value format is specified with a 6-bit `ValueFmt` field and the bit `I`.

If the bit `I` is set, the values are encoded using scaled integers and the `ValueFmt` contains the zigzag-encoded exponent of base 10 for the scaling factor.

As an example, `0x01` is the zigzag-encoded value for `-1`, so the scaling factor is `10^-1 = 0.1`. A temperature value of `23.1 °C` would be stored as `231`.

If the bit `I` is not set, other data types are used to store the value according to below list for `ValueFmt`:

    0x0B: Boolean
    0x0C: UTF-8 string
    0x0D: double
    0x0F: float

### Data

Below sections describe the encoding of a new measurement for four different identified "scenarios".

If a varint as mentioned below does not fit into the available bits, another byte is appended to continue the varint data. The varints are stored in the same order as in [ProtoBuf](https://protobuf.dev/programming-guides/encoding/).

### 1. Time interval constant and value(s) unchanged (least space-consuming)

    00nnnnnn
    n: unsigned varint specifying number of subsequent same samples

RLE is used to store the number of same samples. This allows to store slowly changing values or simple boolean on/off states very efficiently. Even strings like the git commit hash of the used software can be stored as a time series, only consuming a few bytes for every "event" (change of firmware in this case).

### 2. Time interval constant, but value(s) changed (second-least space-consuming)

Integer values are stored with delta-of-delta encoding (see Gorilla paper [1]).

    1xxxxxxx xxxxxxxx
    x: zig-zag varint containing delta-of-delta for value

Floating point variables are XOR'ed with previous value (similar to Gorilla paper) and afterwards only the non-zero bytes are stored according to below method.

    1yyyzzzz xxxxxxxx
    y: number of leading 0-bytes after XOR
    z: number of trailing 0-bytes after XOR
    x: XOR'ed payload data without 0-bytes

For UTF-8 strings the first byte(s) store the length of the string, followed by the actual string:

    10xxxxxx ssssssss
    x: unsigned varint containing length of the string
    s: actual bytes of the string

Within one block of data, each string gets an increasing number (starting from 0) in the order of time of first appearance. Subsequent same strings can reference this number instead of the actual string to save space.

    11xxxxxx
    x: unsigned varint containing above mentioned string number

### 3. Time interval changed, but value(s) the same

In this case we don't need to store the value(s), but only the changed delta-of-delta timestamp.

    010ttttt
    t: zig-zag varint containing delta-of-delta for timestamp

### 4. Both changed

This scenario allows only little compression. The delta-of-delta timestamp is followed by the value.

Integers are stored same as above:

    011ttttt 1xxxxxxx xxxxxxxx
    t: zig-zag varint containing delta-of-delta for timestamp

Also floats are stored same as above:

    011ttttt 1yyyzzzz xxxxxxxx
    see above

## Storage in files

The file name should end with `.lits` and contain the name of the time series, e.g. `node-id/BatVoltage_V.lits`.

A file may contain multiple blocks of data. Information about data type, scaling and timestamp resolution are stored in the block headers as described above. Each block ends with a byte `0x00` followed by an IEEE CRC-32 checksum of the block data incl. the block header, but without the ending zero-byte.

### Magic bytes

    4c 69 54 53 = LiTS

The magic bytes are only used for files and not if the LiTS data is wrapped in the payload of other protocols where the payload format is determined by other means.

## Encoder rules

If a value with the same timestamp is received more than once, only the first value is kept and following values are discarded. (Rationale: Easier implementation than keeping the last one)

Timestamps must be steadily increasing.

# References

[1] Gorilla: A Fast, Scalable, In-Memory Time Series Database, http://www.vldb.org/pvldb/vol8/p1816-teller.pdf
