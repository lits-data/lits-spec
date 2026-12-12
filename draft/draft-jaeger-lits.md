---
title: "LiTS: Lightweight Time Series Format"
abbrev: "LiTS"
# before submission: docname -00, ipr trust200902, remove the work in
# progress note and rename the change log entry
docname: draft-jaeger-lits-latest
category: info
submissiontype: IETF
ipr: none
area: ART
keyword:
  - time series
  - compression
  - Internet of Things
  - CoAP
v: 3

author:
  - name: Martin Jäger
    asciiFullname: Martin Jaeger

normative:
  RFC3339:
  RFC3629:
  IEEE754:
    title: IEEE Standard for Floating-Point Arithmetic
    author:
      org: IEEE
    date: 2019
    seriesinfo:
      IEEE Std: 754-2019
      DOI: 10.1109/IEEESTD.2019.8766229
  ISO3309:
    title: "Information technology - Telecommunications and information exchange between systems - High-level data link control (HDLC) procedures - Frame structure"
    author:
      org: ISO/IEC
    date: 1993
    seriesinfo:
      ISO/IEC: 3309:1993

informative:
  RFC6557:
  RFC6838:
  RFC7252:
  RFC7942:
  RFC8126:
  RFC8428:
  RFC8949:
  RFC9557:
  GORILLA:
    title: "Gorilla: A Fast, Scalable, In-Memory Time Series Database"
    author:
      - name: Tuomas Pelkonen
      - name: Scott Franklin
      - name: Justin Teller
      - name: Paul Cavallaro
      - name: Qi Huang
      - name: Justin Meza
      - name: Kaushik Veeraraghavan
    date: 2015
    seriesinfo:
      "Proceedings of the VLDB Endowment": "Vol. 8, No. 12"
    target: https://www.vldb.org/pvldb/vol8/p1816-teller.pdf
  SPRINTZ:
    title: "Sprintz: Time Series Compression for the Internet of Things"
    author:
      - name: Davis Blalock
      - name: Samuel Madden
      - name: John Guttag
    date: 2018
    seriesinfo:
      "Proceedings of the ACM on Interactive, Mobile, Wearable and Ubiquitous Technologies": "Vol. 2, No. 3"
      DOI: 10.1145/3264903
    target: https://arxiv.org/abs/1808.02515
  PROTOBUF:
    title: "Protocol Buffers Encoding"
    author:
      org: Google
    target: https://protobuf.dev/programming-guides/encoding/
  SENML-UNITS:
    title: "SenML Units"
    author:
      org: IANA
    target: https://www.iana.org/assignments/senml/senml.xhtml#senml-units
  LITS-RS:
    title: "LiTS Rust implementation"
    target: https://github.com/lits-data/lits-rs
  LITS-ZEPHYR:
    title: "LiTS encoder for Zephyr RTOS"
    target: https://github.com/lits-data/lits-zephyr

--- abstract

This document specifies LiTS, a compact binary format for time-series
data. LiTS is designed to be encoded on constrained devices with a few
kilobytes of RAM and to be transmitted over constrained networks (e.g.,
as CoAP payload) or stored in flash memory. Timestamps are stored with
delta-of-delta encoding and values with delta encoding, combined with
run-length encoding, so that regularly sampled and slowly changing data
needs only a fraction of a byte per sample. The data is divided into
independent blocks, which can be decoded on their own and allow to
recover data from corrupted files.

--- note_Work_in_Progress

This document has not been submitted to the IETF yet. It is a working
copy, which may change at any time.

--- middle

# Introduction

Many devices in the Internet of Things record measurements like
temperatures, voltages or energy counters at regular intervals. Storing
or transmitting each sample with a full timestamp and value, as
done by general-purpose formats like SenML {{RFC8428}} in CBOR
{{RFC8949}}, needs several bytes per sample. General-purpose compression
algorithms reduce the size, but need more RAM and flash memory than
available on small microcontrollers.

LiTS (Lightweight Time Series) exploits typical properties of measured
time series to store them compactly. It is based on the following
assumptions about the data:

- The timestamps are strictly increasing, and the time interval between
  samples is mostly constant or at least similar.
- Values change only gradually, so the difference to the previous value
  is typically small.
- Many values don't change at all for longer periods, e.g., states of
  switches or counters which are not in use.

Based on these assumptions, LiTS has the following design goals:

- Compact: Timestamps and values are stored as the difference to the
  previous sample, which needs only a few bits for typical data.
  Consecutive samples without change are combined into a single count
  (run-length encoding).
- Simple: All data is byte-aligned and processed with integer
  arithmetic, so that an encoder can be implemented on microcontrollers
  with a few kB of RAM and less than 1 MB of flash memory.
- Robust: The data is divided into blocks which describe their own data
  format and can be decoded independently of each other (see
  {{overview}}). If parts of the data are lost or corrupted, the
  remaining blocks can still be decoded.

A LiTS file or network message contains the samples of exactly one time
series. Multiple values sampled at the same time, e.g., the three axes
of an accelerometer, can be stored together as a vector ({{vectors}}).
LiTS is a format for storage and transmission only. Querying or
aggregating the data is left to the applications.

## Conventions and Terminology

{::boilerplate bcp14-tagged}

Paragraphs starting with "Note:" are informative.

Bits are numbered from 0 (least significant) to 7 (most significant).
Bit patterns like `10Cxxxxx` are written with the most significant bit
first; letters denote fields described below the pattern.

This document uses the following terms:

| Term | Meaning |
|------|---------|
| Time series | Sequence of samples of one quantity, e.g., the battery voltage of a device |
| Sample | A timestamp and the value(s) at this time; a value may be missing |
| Channel | One of the values of a vector, e.g., the x axis of an accelerometer |
| Vector | The values of all channels sampled at the same time, sharing one timestamp |
| Block | Header and encoded samples; each block can be decoded independently |
| Relative timestamp `t[k]` | Timestamp of sample `k` relative to the `StartTime` of the block |
| Time interval `d[k]` | `t[k] - t[k-1]` |
| Delta-of-delta `dd[k]` | Change of the time interval, `d[k] - d[k-1]` |
| Delta | Difference of a value to the previous value of the same channel |
| Token | Encoded unit of the block data, describing one or more samples (or values of a vector), see {{tokens}} |
| Tag | Most significant bits of the first byte of a token, which identify the token type |
| Varint | Variable-length encoding of an integer, see {{varint}} |
| Critical / ancillary extension | Header extension which is required / not required to decode the data |
{: title="Terminology"}

# Overview {#overview}

The time-series data is divided into individual blocks. Each block has
its own header describing the data format, followed by the encoded
samples:

~~~
Data    = Checked / Plain
Checked = "LiTS" [Block 0x00 CRC-32] [Block 0x00 CRC-32] ...
Plain   = Block [0x00 Block] ... [0x00]
Block   = Header Token Token ...
Header  = 3 fixed bytes, StartTime (varint), [header extensions]
Token   = one of the token types A to D, identified by a tag
~~~

A sequence of blocks is stored or transmitted in one of two framings
({{framing}}): *Checked* data starts with magic bytes and contains a
checksum after each block, as used for files. *Plain* data contains only
the blocks, separated by a zero byte, as used for network messages with
small payloads. A complete annotated file is shown in {{example}}.

Note: The block size can be chosen during compression of the data
depending on available memory, latency and reliability requirements. A
block size of around 1 KiB seems feasible for many use cases. Larger
block sizes increase the overall compression, whereas smaller block
size allows to recover more data from corrupted files. If LiTS data is
directly sent over a network connection, each message has to contain
complete blocks, so a block should ideally fit into one message (e.g., a
single CoAP packet {{RFC7252}}). For live data
with slow sampling rate it may be preferable to use smaller block sizes
so that it does not take too long to fill up and send out one block of
data.

# Primitive Encodings

## Varint {#varint}

Unsigned integers of variable size are stored as varints: each byte
contains 7 bits of the integer, least significant group first, and bit 7
(`C`) is set if another byte follows. The byte layout is the same as for
unsigned LEB128 and Protocol Buffers varints {{PROTOBUF}}, but unlike
in Protocol Buffers, the encoding MUST be minimal (see below).

In tokens ({{tokens}}), a varint can also start in the first byte after
the tag. The first byte then contains only the bits below the tag, the
highest of them being `C`. For example, `10Cxxxxx` stores 5 bits of the
varint in the first byte and 7 bits in each following byte.

Varints MUST be encoded with the minimum number of bytes, i.e., the last
byte MUST NOT have all payload bits zero unless it is the only byte, so
that each value has exactly one encoding. Varints contain unsigned
64-bit integers and have at most 10 bytes. Decoders MUST reject a block
with a varint which is not minimal or doesn't fit into 64 bits.

## Zig-zag Encoding {#zigzag}

Signed values are converted to unsigned values with zig-zag encoding
(same as in Protocol Buffers) before they are stored as a varint, so
that values with a small magnitude need only a few bits, independent of
their sign. With `n` as signed 64-bit integer, `z` as unsigned 64-bit
integer and `>>` as arithmetic shift for signed integers:

~~~
encoding: z = (n << 1) ^ (n >> 63)
decoding: n = (z >> 1) ^ -(z & 1)

0 -> 0, -1 -> 1, 1 -> 2, -2 -> 3, 2 -> 4, ...
~~~

## Byte Order {#byte-order}

Multi-byte values with a fixed size (the bytes of floating point values
and the CRC) are stored in little-endian order (least significant byte
first), independent of the byte order of the machine.

Note: Little-endian is used instead of the big-endian "network byte
order" for consistency: LiTS always stores the least significant part
first, also for varints ({{varint}}) and for the bits of packed groups
({{packed}}). It also matches the native byte order of almost all
current microcontrollers and processors.

# Block Header {#header}

The block header consists of three fixed bytes, followed by the start
timestamp of the block and optional header extensions:

~~~
 7 6 5 4 3 2 1 0 7 6 5 4 3 2 1 0 7 6 5 4 3 2 1 0
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Ver | TimeUnit|  TimeZone   |E|   ValueFmt    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| StartTime (unsigned varint, 1 or more bytes) ...
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
| Header extensions (only if E is set) ...
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
~~~
{: title="Block header"}

| Byte | Bits | Width | Field | Meaning |
|------|------|-------|-------|---------|
| 0 | 7-5 | 3 | `Ver` | Format version ({{version}}) |
| 0 | 4-0 | 5 | `TimeUnit` | Unit of the timestamps ({{time-unit}}) |
| 1 | 7-1 | 7 | `TimeZone` | Local UTC offset, or relative time ({{time-zone}}) |
| 1 | 0 | 1 | `E` | Header extensions follow ({{extensions}}) |
| 2 | 7-0 | 8 | `ValueFmt` | Value format, incl. scaling factor for integers ({{value-format}}) |
| 3... | | varint | `StartTime` | Start timestamp of the block ({{start-time}}) |
{: title="Header fields"}

## Format Version (Ver) {#version}

The version of this specification is 1 (encoded as `0b001`). Decoders
MUST reject a block with a different version.

The versions 0 and 2 are reserved and will not be used:

- Together with the unused `TimeUnit` code `0x1F` ({{time-unit}}),
  version 0 ensures that the first byte of a block is never `0x00` or
  `0xFF`, so that zero-initialized memory or erased flash can't be
  mistaken for a block.
- With version 2, the first byte of a block would be in the range `0x40`
  to `0x5F`, which includes the first byte of the magic bytes "LiTS"
  (`0x4C`, see {{framing}}). As version 2 is not used, the magic bytes
  can be distinguished from a block by the first byte.

## Time Unit (TimeUnit) {#time-unit}

The unit of the timestamps is encoded in a 5-bit unsigned integer
value:

| Code | Unit |
|------|------|
| `0x00` | seconds |
| `0x01` | 10^-1 seconds |
| `0x02` | 10^-2 seconds |
| `0x03` | 10^-3 seconds (milliseconds) |
| ... | ... |
| `0x18` | 10^-24 seconds (yoctoseconds) |
| `0x19` | minute |
| `0x1A` | hour |
| `0x1B` | day |
| `0x1C` | week |
| `0x1D` | month |
| `0x1E` | year |
| `0x1F` | reserved, MUST NOT be used |
{: title="Time units"}

The units from seconds up to hours have a fixed duration (1 min = 60 s,
1 hour = 3600 s). Absolute timestamps in these units are counted in UTC,
the local time can be derived using the `TimeZone` field.

Days, weeks, months and years are *calendar units* which don't have a
fixed duration (e.g., due to leap years or days with 23 or 25 hours at
daylight saving time changes). Absolute timestamps in calendar units
are the index of the calendar period in local time since the epoch:

~~~
day:   number of days since 1970-01-01 (local date)
week:  number of ISO weeks (starting on Monday) since Monday
       1969-12-29, i.e., week = floor((day + 3) / 7)
month: (year - 1970) * 12 + (month - 1), e.g., 0 = January 1970
year:  year - 1970, e.g., 56 = 2026
~~~

A timestamp in a calendar unit identifies the entire period, e.g., a
value with a month timestamp is typically an aggregate for the entire
month, like the electricity consumption per month. Even though the
periods have different durations, the index increases by exactly 1 per
period, so regularly aggregated data can be run-length encoded very
efficiently.

For relative time (see {{time-zone}}), the calendar units simply count
periods since the beginning of the measurement.

## Start Time (StartTime) {#start-time}

The `StartTime` field contains the start timestamp of the block in the
unit given by `TimeUnit`, stored as an unsigned varint ({{varint}}). For
absolute time, `StartTime` is counted from the Unix epoch (1 January
1970, 00:00 UTC). For relative time (see {{time-zone}}), it is a value
counted from the beginning of the measurement (e.g., `0` for the first
block of a measurement).

`StartTime` MUST fit into an unsigned 64-bit integer. Therefore,
absolute time is only possible with time units of 1 ns or coarser
(absolute timestamps in nanoseconds fit into 64 bits until the year
2554). Finer time units can be used with relative time.

The timestamps of the samples within the block are always stored
relative to `StartTime`, i.e., the actual timestamp of a sample is
`StartTime + t[k]`. Encoders SHOULD use the timestamp of the first
sample of the block as `StartTime`, so that the stored relative
timestamps start at 0.

The relative timestamps and time intervals are signed 64-bit integers.
If a timestamp is more than `2^63 - 1` after the `StartTime` of the
current block, the encoder MUST start a new block.

## Time Zone (TimeZone) {#time-zone}

The 7-bit `TimeZone` field specifies whether the timestamps are
absolute or relative and, for absolute time, the local UTC offset at
the location where the data was recorded. It consists of the following
bit fields (bit numbers refer to byte 1 of the header):

| Bits | Width | Field | Meaning |
|------|-------|-------|---------|
| 7 | 1 | Sign | `0` = positive offset (`+`), `1` = negative offset (`-`) |
| 6-3 | 4 | Hours | Hours of the UTC offset (0 to 15) |
| 2-1 | 2 | Quarters | Minutes of the UTC offset in steps of 15 minutes (0 to 3) |
{: title="TimeZone bit fields"}

The UTC offset is `±hh:mm` with the sign given by `Sign`, `hh =
Hours` and `mm = Quarters * 15`, e.g., `+01:00` (`0b0000100`), `+05:45`
(`0b0010111`) or `-05:00` (`0b1010100`). This covers all offsets in use
(currently -12:00 to +14:00).

The following values have a special meaning:

| Value | Offset | Meaning |
|-------|--------|---------|
| `0b0000000` | `+00:00` | absolute time, local time is UTC |
| `0b1000000` | `-00:00` | absolute time, local offset unknown |
| `0b1111111` | (`-15:45`) | relative time (counted from the beginning of the measurement) |
{: title="Special TimeZone values"}

The offset `-00:00` has the same meaning as in {{Section 4.3 of RFC3339}}
(written as `Z` since {{RFC9557}}): the timestamps are in UTC, but the
local offset is unknown. In contrast, `+00:00` is a regular offset,
meaning that the local time is UTC. The value with all bits set
(`-15:45`) is not a valid offset, it indicates relative time.

For units from seconds up to hours, the offset is metadata that allows
to determine the local time of a sample. For calendar units, the offset
defines the boundaries of the periods (e.g., a day starts at local
midnight) and is needed to convert the period to UTC.

A fixed offset can't describe daylight saving time (DST) changes. For
units from seconds up to hours, the offset applies to the entire block
and a new block MUST be started if the local offset changes. For
calendar units, a single block typically spans DST
changes (e.g., monthly data for a year). In this case, the field
contains the offset valid at `StartTime` and decoders MAY use it as an
approximation when converting to UTC. The period indices themselves are
unaffected, as they are already counted in local time.

### Time Zone Name {#time-zone-name}

The exact local time, including DST changes, can be described with the
optional time zone name header extension ({{ancillary}}), which
contains a name of the time zone database {{RFC6557}} (e.g.,
`Europe/Berlin`). The local time of a sample, and for calendar units
the boundaries of the periods, are then determined by the rules of the
named time zone. The combination of `TimeZone` and the time zone name
corresponds to an offset with time zone suffix as defined in
{{RFC9557}}:

- With the offset `-00:00` (like `Z[Europe/Berlin]` in {{RFC9557}}),
  the local offset is only given by the time zone name. As the
  `TimeZone` field doesn't change at DST changes, blocks with units from
  seconds up to hours don't need to be split. Encoders SHOULD use
  `-00:00` if a time zone name is specified.
- With any other offset (like `+01:00[Europe/Berlin]` in {{RFC9557}}),
  the offset MUST be the offset of the named time zone at `StartTime`
  (for units from seconds up to hours, for all samples of the block).
  This allows decoders without access to the time zone database to
  determine the local time.

If the offset is not consistent with the time zone name, decoders
SHOULD use the offset and MAY ignore the time zone name. Decoders
without access to the time zone database can't determine the local time
for blocks with `-00:00` and a time zone name, but the absolute
timestamps (in UTC) are still valid for units from seconds up to hours.

For relative time, the time zone name has no meaning and SHOULD NOT be
specified.

## Value Format (ValueFmt) {#value-format}

The value format is specified by the `ValueFmt` byte:

| Bits | Format |
|------|--------|
| `00000000` (`0x00`) | unsigned integer, 8 bits |
| `00000001` (`0x01`) | unsigned integer, 16 bits |
| `00000010` (`0x02`) | unsigned integer, 32 bits |
| `00000011` (`0x03`) | unsigned integer, 64 bits |
| `00000100` (`0x04`) | signed integer, 8 bits |
| `00000101` (`0x05`) | signed integer, 16 bits |
| `00000110` (`0x06`) | signed integer, 32 bits |
| `00000111` (`0x07`) | signed integer, 64 bits |
| `00001000` (`0x08`) | bit field, 8 bits |
| `00001001` (`0x09`) | bit field, 16 bits |
| `00001010` (`0x0A`) | bit field, 32 bits |
| `00001011` (`0x0B`) | bit field, 64 bits |
| `00001100` (`0x0C`) | Boolean |
| `00001101` (`0x0D`) | reserved |
| `00001110` (`0x0E`) | float, binary32 of {{IEEE754}} |
| `00001111` (`0x0F`) | double, binary64 of {{IEEE754}} |
| `00010000` (`0x10`) | UTF-8 string {{RFC3629}} |
| `00010001` (`0x11`) | binary data |
| `00010010` - `00111111` (`0x12` - `0x3F`) | reserved |
| `01xxxxxx` | scaled integer, x: base-10 exponent (6-bit two's complement, -32 to 31, except 0) |
| `1xxxxxxx` | scaled integer, x: base-2 exponent (7-bit two's complement, -64 to 63, except 0) |
{: title="Value formats"}

Decoders MUST reject a block with a reserved value format or a scaled
integer with an exponent of 0. Reserved value formats may be defined by
future updates of this specification.

For scaled integers, the actual value is the stored integer multiplied
by the scaling factor `2^x` or `10^x`. Integers without scaling are
stored with the unsigned or signed integer formats.

As an example, `0x7F` specifies a base-10 exponent of `-1`, so the
scaling factor is `10^-1 = 0.1`. A temperature value of 23.1 degrees
Celsius would be stored as `231`.

Integers can be compressed much more efficiently than floating point
numbers, whose bit patterns change in many bits even for small changes
of the value. Therefore, floating point values SHOULD be stored as
scaled integers if their resolution is known.

Scaled integers are signed 64-bit integers, the other integer formats
have a size of `n` bytes as given in the table. Integer deltas are
calculated with two's complement wrap-around arithmetic modulo `2^b`,
with `b = 64` for scaled integers and `b = 8n` for the other integer
formats: the encoder calculates `delta = v[k] - v[k-1]` modulo `2^b` and
interprets the result as signed `b`-bit integer, the decoder calculates
`v[k] = v[k-1] + delta` modulo `2^b` and interprets the result as signed
or unsigned integer according to the value format. This way, each delta
fits into a signed 64-bit integer, which is then zig-zag encoded into
an unsigned 64-bit integer (varint with at most 10 bytes), and the
decoder still restores the exact value. Values outside the range of the
value format can't be stored.

Example: For scaled integers with `v[k-1] = -2^63` and
`v[k] = 2^63 - 1`, the exact difference `2^64 - 1` wraps around to the
delta `-1` (zig-zag encoded `1`, stored in a single byte). The decoder
calculates `-2^63 + (-1)`, which wraps around to `2^63 - 1`.

Example: A 16-bit unsigned counter which wraps around from `65534` to
`2` is stored with the delta `+4`, as `2 - 65534 = -65532` is `4` modulo
`2^16`.

Note: The base-2 exponent allows to store values of sensors with a
binary resolution without increasing the stored numbers. For example, a
temperature sensor with a resolution of 1/16 degrees Celsius can be
stored with a base-2 exponent of `-4` (`0xFC`). With a base-10 exponent,
a resolution of `10^-4` would be needed and each step would be stored as
625.

## Header Extensions {#extensions}

If the bit `E` is set, header extensions follow after the `StartTime`
field. Each extension is stored as a type-length-value (TLV) record:

~~~
tttttttt Cxxxxxxx [Cxxxxxxx ...] vvvvvvvv ...
t: extension type (1 byte)
x: unsigned varint containing the length of the value in bytes
v: value
~~~

The list of extensions is terminated by a type byte `0x00` (without
length and value).

The type determines the category of an extension:

| Type | Category |
|------|----------|
| `0x00` | end of extension list |
| `0x01` - `0x3F` | critical |
| `0x40` - `0x7F` | ancillary |
| `0x80` - `0xBF` | application-specific, critical |
| `0xC0` - `0xFF` | application-specific, ancillary |
{: title="Extension type ranges"}

*Critical* extensions may change the encoding or the interpretation of
the data (e.g., an additional scaling factor). Decoders MUST reject a
block with an unknown critical extension. *Ancillary* extensions contain
metadata only, and decoders MUST skip unknown ancillary extensions using
the length field. Application-specific types are not defined by this
specification.

### Critical Extensions {#critical}

The following critical extension types are defined:

| Type | Content |
|------|---------|
| `0x01` | number of channels for vectors ({{vectors}}), unsigned varint, at least 2 |
{: title="Critical extensions"}

All other types up to `0x3F` are reserved.

The value of the extension `0x01` MUST consist of exactly one varint. A
single channel is specified by omitting the extension, so that each
block has only one encoding. Decoders MUST reject a block with a channel
count of 0 or 1 or with additional bytes in the value.

Critical extensions are required to decode the data, so they MUST be
contained in every block where they apply. This keeps each block
decodable on its own, e.g., if the blocks are sent as separate messages
or if the first block of a file is corrupted.

### Ancillary Extensions {#ancillary}

The following ancillary extension types are defined (all values are
UTF-8 strings without terminating zero byte):

| Type | Content | Example |
|------|---------|---------|
| `0x40` | device ID | |
| `0x41` | name of the time series | `BatVoltage` |
| `0x42` | channel names for vectors | `x,y,z` |
| `0x43` | unit of the values | `V` or `Cel` |
| `0x44` | time zone name ({{time-zone-name}}) | `Europe/Berlin` |
{: title="Ancillary extensions"}

For vectors ({{vectors}}), the name extension `0x41` contains the name
of the entire time series (e.g., "Acceleration"). Additionally, the
channels can optionally be named with the extension `0x42`, which
contains the names of all channels in the order of the channels,
separated by commas. Channel names MUST NOT contain commas. If the
channel names are not specified, the channels are identified by their
index (starting from 0). The unit applies to all channels.

The unit is an arbitrary string. To simplify the exchange of data with
other systems, it is RECOMMENDED to use the unit names of the SenML
units registry {{SENML-UNITS}} (e.g., "V", "A", "Cel", "W" or "kWh")
where possible.

Ancillary extensions contain metadata of the entire time series. To
save space, encoders MAY store them only in the first block of a file
or omit them entirely if the metadata is known by other means (e.g.,
from the file name or the CoAP resource). Encoders MAY repeat them in
subsequent blocks, so that the metadata can still be recovered if the
first block is corrupted. If an ancillary extension is contained in
multiple blocks of the same time series, it MUST have the same value in
all blocks.

# Sample Encoding {#sample-encoding}

## Encoding State {#state}

Timestamps are stored with delta-of-delta encoding (as in {{GORILLA}}),
values relative to the previous value. Encoder and decoder therefore
keep the following state:

- previous relative timestamp `t[k-1]` (relative to `StartTime` from the
  header)
- previous time interval `d[k-1] = t[k-1] - t[k-2]`
- previous value `v[k-1]` (for floats: its bit pattern), one for each
  channel in case of vectors ({{vectors}})

A new sample `(t[k], v[k])` is encoded as

~~~
timestamp: dd[k] = (t[k] - t[k-1]) - d[k-1]
value:     delta[k] = v[k] - v[k-1]    (integers)
           xor[k] = v[k] XOR v[k-1]    (floats)
~~~

The time interval is considered *constant* if `dd[k] = 0` and the value
is considered *unchanged* if `delta[k] = 0` (or `xor[k] = 0` for floats).

Every sample updates `t[k-1]` and `d[k-1]` for the next one, regardless
of how it is encoded. Only tokens of type C and D change the interval,
which then applies to all following samples until the next token of
type C or D.

Timestamps MUST be strictly increasing within a block, i.e., the time
interval `d[k]` of every sample except the first one of the block is
greater than 0. Decoders MUST reject a block with an interval of 0 or
less. If an encoder receives a sample with the same timestamp as the
previous one, only the first sample is kept. If the timestamp is earlier
than the previous one (e.g., after a correction of the real-time clock),
the encoder MUST start a new block.

At the beginning of each block, the complete state is set to zero
(previous timestamp 0, previous interval 0, previous value 0 or all-zero
bit pattern for floats, empty string for strings). Hence, no special
encoding is needed for the first sample: its timestamp is stored as
delta-of-delta vs. 0, i.e., the relative timestamp itself (normally 0,
see {{start-time}}), and its value is stored as delta vs. 0, i.e., the
value itself.

Example for a series sampled every 10 s starting at the absolute time
`1700000000`: the header contains `StartTime = 1700000000`, the relative
timestamps are `0, 10, 20, 30, ...` and the stored delta-of-deltas are
`0, 10, 0, 0, ...`.

## Token Types {#tokens}

The data of a block is a sequence of tokens. Each token adds one or more
samples, based on the encoding state ({{state}}). For vectors, the
tokens refer to the values of the individual channels instead of
samples, see {{vectors}}.

The type of a token is identified by the tag in the most significant
bits of its first byte: `00` for type A, `1` for type B, `010` for type
C and `011` for type D.

### Repetition (A) {#repetition}

~~~
00Cnnnnn [Cnnnnnnn ...]
n: unsigned varint containing the number of repetitions
~~~

The previous sample is repeated `n` times at the previous interval,
i.e., each repetition adds a sample with the timestamp
`t[k-1] + d[k-1]` and the previous value, including its missing state
({{missing}}). Encoders use this token type for consecutive samples at
a constant interval with unchanged value (run-length encoding). A
pending repetition MUST be written before a block is finished.

The count is always at least 1, so the byte `0x00` never occurs at the
start of a token and can be used as the end-of-block marker
({{end-of-block}}).

### Value (B) {#value-only}

~~~
1vvvvvvv [vvvvvvvv ...]
v: remaining bits of the value encoding
~~~

The token consists only of a value encoding ({{values}}), whose first
bit is always set and serves as tag. It adds a
sample at the previous interval, i.e., with the timestamp
`t[k-1] + d[k-1]`, and the decoded value. A packed group ({{packed}})
adds 8 samples. Encoders use this token type for samples at a constant
interval with changed value.

### Interval (C) {#time-only}

~~~
010Ctttt [Cttttttt ...]
t: zig-zag varint containing delta-of-delta of the timestamp
~~~

The interval is changed by the delta-of-delta (`d[k] = d[k-1] + dd[k]`),
and a sample with the timestamp `t[k-1] + d[k]` and the previous value
(including its missing state) is added. Encoders use this token type
for samples with changed interval, but unchanged value.

### Interval and Value (D) {#time-value}

~~~
011Ctttt [Cttttttt ...] 1vvvvvvv [vvvvvvvv ...]
t: zig-zag varint containing delta-of-delta of the timestamp
v: remaining bits of the value encoding
~~~

The interval is changed as for type C, and a sample with the timestamp
`t[k-1] + d[k]` and the decoded value ({{values}}) is added. Encoders
use this token type for samples with changed interval and changed
value.

Decoders MUST reject a block if the byte after the delta-of-delta is
not the start of a value encoding (i.e., bit 7 is not set).

## Value Encodings {#values}

In tokens of type B and D, the value is stored with one of
the following encodings, depending on the value format from the header
({{value-format}}). All value encodings start with bit 7 set. The
meaning of the remaining bits depends on the value format, e.g.,
`10Cxxxxx` is an integer delta for integers, but a string length for
strings.

### Integer Values {#integers}

Integer values are stored as the delta to the previous value.

~~~
10Cxxxxx [Cxxxxxxx ...]
x: zig-zag varint containing delta for value
~~~

Note: Delta-of-delta encoding is not used for values, because for noisy
measurements it increases the magnitude of the stored numbers (the
variance of the delta-of-delta of uncorrelated noise is three times the
variance of the delta).

#### Packed Groups {#packed}

For noisy signals, most samples change, so each sample needs at least
one byte with above encoding. To store such data more efficiently, the
deltas of 8 subsequent samples can be bit-packed into a group, similar
to {{SPRINTZ}}:

~~~
11bbbbbb pppppppp ...
b: bit width minus 1 (0 to 62, i.e., 1 to 63 bits per delta)
p: 8 zig-zag encoded deltas with b+1 bits each (b+1 bytes in total)
~~~

The value `b = 63` (i.e., the byte `0xFF`) is not a packed group, but the
missing value marker ({{missing}}). Deltas which need 64 bits after
zig-zag encoding (i.e., deltas with a magnitude of at least 2^62) can't
be stored in packed groups and MUST be stored individually.

All 8 samples of a group are at constant time interval. The deltas are
calculated in the same way as for single samples, i.e., each delta
refers to the value of the previous sample (the last value before the
group for the first delta, the previous sample within the group for the
following deltas). After the group, the value of the 8th sample is the
previous value for the next sample.

A packed group MAY also be used in a token of type D. In this case, the
changed interval applies to the first sample of the group and the
remaining 7 samples follow at the new constant interval.

The bit width is the number of bits needed for the largest zig-zag
encoded delta of the group. The deltas are packed with the least
significant bit first: the first delta occupies the lowest bits of the
first byte, the following deltas are appended towards the higher bits
and bytes.

Example: The deltas `2, -1, 0, 3, -2, 1, -3, 2` are zig-zag encoded to
`4, 1, 0, 6, 3, 2, 5, 4`. The largest value 6 needs 3 bits, so the group
is stored in 1 + 3 bytes:

~~~
11000010 00001100 00111100 10010101
~~~

Packed groups can't contain missing values. Whether samples are packed
or encoded individually is up to the encoder.

#### Booleans {#booleans}

Boolean values are stored like integers with `false = 0` and `true = 1`.
So a change from `false` to `true` is stored as delta `+1` (`0x82`) and a
change from `true` to `false` as delta `-1` (`0x81`). Decoders MUST
reject a block if a delta results in a value other than 0 or 1.

### Floating Point Values and Bit Fields {#floats}

Floating point values and bit fields are XOR'ed with the previous value
(as in {{GORILLA}}, where the XOR is the floating-point equivalent of
the delta) and afterwards only the bytes between the leading and
trailing zero bytes are stored:

~~~
1yyyzzzz xxxxxxxx ...
y: number of leading 0-bytes after XOR
z: number of trailing 0-bytes after XOR
x: remaining bytes of the XOR'ed value
~~~

For the XOR operation, the value is interpreted as an unsigned integer
with a size of `n` bytes: the {{IEEE754}} bit pattern for floats
(`n = 4`) and doubles (`n = 8`), and the bit field itself for bit fields
(`n = 1`, `2`, `4` or `8` according to the value format). Leading zero
bytes are the most significant bytes of this integer, trailing zero
bytes the least significant bytes. The remaining bytes are stored in
little-endian order ({{byte-order}}).

The sum of leading and trailing zero bytes MUST be less than `n`, so
that at least one byte remains, with one exception: an XOR result of 0
is stored as `y = 0` and `z = n` without remaining bytes. As an
unchanged value is stored more compactly with a token of type A or C,
this is only needed for bit fields after a missing value ({{missing}}).
Decoders MUST reject a block with any other combination of `y` and `z`
which leaves no remaining bytes or exceeds `n`.

Note: Bit fields are intended for flags like error states, where single
bits change. With delta encoding, a change of a high bit results in a
large delta, whereas the XOR only contains the changed bits, so that a
single changed bit needs only 2 bytes.

Example: The XOR result `0x00123400` of two floats has 1 leading and 1
trailing zero byte, so it is stored as

~~~
10010001 00110100 00010010
~~~

### Strings and Binary Data {#strings}

UTF-8 strings and binary data (opaque bytes) are encoded identically
and are both referred to as strings below. The first byte(s) store the
length of the string, followed by its bytes:

~~~
10Cxxxxx [Cxxxxxxx ...] ssssssss ...
x: unsigned varint containing length of the string in bytes
s: actual bytes of the string
~~~

Within one block of data, each non-empty string stored with its length
and bytes gets an increasing number (starting from 0) in the order of
appearance. Subsequent same strings can reference this number instead
of the actual string to save space. Encoders SHOULD always reference
strings which are already in this table instead of storing them again.
The empty string is not added to this table, as it is already encoded
in a single byte.

~~~
11Cxxxxx [Cxxxxxxx ...]
x: unsigned varint containing above mentioned string number
~~~

Decoders MUST reject a block with a string of the UTF-8 string format
which is not valid UTF-8, or with a reference to a number which is not
yet contained in the string table.

Note: The size of the string table is not limited explicitly, but it is
bounded by the block size, as each entry needs at least 2 bytes in the
block. A decoder with little memory can store the entries as references
to the positions of the strings in the block instead of copying them.

## Missing Values {#missing}

A sample may have a timestamp but no valid value, e.g., if a sensor
could not be read. For integer, Boolean and bit field values, the single
byte
`0xFF` as value encoding marks the sample as missing ("NaN"), either as
token of type B (only the byte `0xFF`) or after the delta-of-delta in a
token of type D. For bit fields, `0xFF` is not a valid XOR encoding, as
`y + z` would exceed `n`.

A missing value does not change the stored previous value `v[k-1]`: the
next valid value is stored as delta (or XOR for bit fields) to the last
valid value and ends the missing state. A sensor outage needs only a few bytes, e.g.,
`0xFF 0x05` for six consecutive missing samples at constant interval.

If the next valid value is equal to the last valid value, it is stored
with a delta of 0 (`0x80`), or for bit fields with an XOR of 0 (e.g.,
`0x82` for 16 bits). Example for the values `5, missing, missing,
5, 5` at constant interval:

~~~
10001010   value 5 (delta +5)
11111111   value missing
00000001   repetition 1: value still missing
10000000   value 5 again (delta 0 to the last valid value)
00000001   repetition 1: value unchanged
~~~

For valid values, a delta or XOR of 0 is equivalent to a repetition
count of 1.
Encoders SHOULD use a token of type A in this case, but decoders MUST
accept both.

For strings and binary data, `0x80` is the empty string (length 0),
which also serves as the missing value, i.e., an empty string and a
missing string are considered the same. As the string state is reset to
the empty string at the beginning of each block, a block starts in the
missing state for strings.

Floating point values use the native {{IEEE754}} NaN instead of the
`0xFF` marker. Encoders SHOULD always use the canonical quiet NaN bit
pattern (`0x7FC00000` for float, `0x7FF8000000000000` for double), so
that consecutive NaNs XOR to zero and can be run-length encoded.

## Vectors {#vectors}

Multiple values of similar data which are sampled at the same time
(e.g., the 3 axes of an accelerometer or the cell voltages of a battery)
can be stored as a vector in one block. All values of a vector share the
same timestamp, so irregular timestamps have to be stored only once, and
the metadata applies to all channels.

All channels of a vector SHOULD describe the same quantity with the same
unit and resolution. Unrelated quantities (e.g., temperature and
humidity of the same sensor) SHOULD be stored as separate time series,
as they share neither the value format nor the unit, and their values
usually change independently of each other, which reduces the
efficiency of run-length encoding in a vector.

The number of channels `N` is specified with the critical header
extension `0x01` ({{critical}}). Without this extension, a block
contains a single channel (`N = 1`), as described in the previous
sections. All channels have the same value format and scaling factor.

The values of a vector are stored in the order of the channels,
followed by the values of the next vector:

~~~
v0[0] v1[0] ... vN-1[0] v0[1] v1[1] ... vN-1[1] v0[2] ...
~~~

Each value is encoded with the same token types as for a single
channel, with the following rules:

- Each channel has its own previous value `v[k-1]` in the encoding
  state. A delta (or XOR for floats) always refers to the previous value
  of the same channel, not to the previous value in the stream. Within
  one block, all channels share the same string table.
- The timestamp and the time interval exist only once for all channels.
  Tokens of type C and D, which change the interval, are only allowed
  for the first channel and apply to the entire vector. Decoders MUST
  reject a block with a token of type C or D at the position of another
  channel.
- Tokens of type A and B refer to individual values, which are counted
  in the order of the stream. A token of type A repeats the given number
  of subsequent values in the stream, where each value is the previous
  value of its own channel. A repetition MAY continue from one vector
  into the next one if the time interval is constant. A packed group
  contains 8 subsequent values of the stream, each with a delta to the
  previous value of its own channel, and MAY also span multiple vectors
  (at constant time interval).
- A block always contains complete vectors. Decoders MUST reject a block
  which ends within a vector.

Example for an accelerometer with 3 channels (x, y, z) in the middle of
a block, where the previous vector was `x = 0, y = 0, z = 0` and the time
interval is constant:

~~~
vector 0:  x = 3, y = -1, z = 0
vector 1:  x = 3, y = -1, z = 1
vector 2:  x = 3, y = -1, z = 1
vector 3:  x = 5, ... (time interval changed by +1)

10000110   x[0]: delta +3
10000001   y[0]: delta -1
00000011   repetition 3: z[0], x[1] and y[1] unchanged
10000010   z[1]: delta +1
00000011   repetition 3: x[2], y[2] and z[2] unchanged
01100010   x[3]: time interval changed by +1, ...
10000100   ... delta +2
~~~

# Block Sequences {#sequences}

As every block contains a complete header, the following header fields
MAY change from one block to the next one within the same time series:

- `TimeUnit` (e.g., switching to a lower sampling rate)
- `TimeZone` (e.g., at DST changes or if the time is synchronized and
  switches from relative to absolute time)
- `ValueFmt` (e.g., a different scaling factor after a firmware update)

The number of channels and the meaning of the values MUST be the same in
all blocks of a time series.

Timestamps are strictly increasing within a block, but not necessarily
across blocks. If the clock of the device goes backwards, a new block is
started (see {{state}}) and its `StartTime` may be earlier than the
last timestamp of the previous block. Readers MUST NOT assume that the
blocks of a time series are sorted by time or that their time ranges
don't overlap.

# Framing {#framing}

A sequence of one or more blocks of the same time series is stored or
transmitted in one of two framings:

- *Checked* framing ({{files}}) starts with the magic bytes "LiTS" and
  contains a checksum after each block. It is used for files and
  whenever the data is stored or forwarded, so that corrupted blocks can
  be detected and skipped.
- *Plain* framing ({{network}}) contains only the blocks, without magic
  bytes and checksums. It is used for network messages where the
  integrity of the payload is ensured by the network protocol and the
  overhead of the checksums matters (e.g., LoRaWAN or CoAP).

Both framings use the same media type ({{media-type}}). A reader
distinguishes them by the first byte: `0x4C` (the first magic byte) can't
be the first byte of a block, as the version 2 is reserved
({{version}}).

## End of Block {#end-of-block}

The data of a block is terminated by a byte `0x00` at the position
where the next token would start. The byte `0x00` may occur within a
token (e.g., in the bytes of a float, a string or a packed group). It
only marks the end of the block at the start of a token, where it can't
occur otherwise.

In plain framing, the end of the last block may also be given by the end
of the data (see {{network}}).

Decoders MUST reject a block which ends within the header or within a
token (except for incomplete blocks in files, see {{incomplete}}).

## Checked Framing (Files) {#files}

Checked data starts with the magic bytes "LiTS" (`4c 69 54 53`),
followed by one or more blocks, each terminated by the byte `0x00` and a
checksum:

~~~
"LiTS" [header | data | 0x00 | CRC] [header | data | 0x00 | CRC] ...
~~~

The CRC is a CRC-32 checksum (the 32-bit frame check sequence of
{{ISO3309}}, as used in Ethernet, ZIP and PNG) of the block header and
data without the ending zero byte, stored in little-endian byte order.

Files MUST use checked framing. The file name SHOULD end with `.lits` and
contain the name of the time series, e.g., `node-id/BatVoltage_V.lits`.

### Reading a File

A reader processes a file as follows:

1. Read and check the magic bytes. The first block header follows
   immediately.
2. Read the block header: the three fixed bytes, `StartTime` and the
   header extensions (if `E` is set).
3. Decode the tokens of the data one after the other.
4. If the byte at the start of the next token is `0x00`, the data of the
   block is complete. The following 4 bytes contain the CRC.
5. Check the CRC. The next byte is the first byte of the next block
   header (continue with step 2) or the end of the file.

### Recovery of Corrupted Files {#recovery}

If a block is corrupted (i.e., the CRC check fails or the block can't be
parsed), its data MUST be discarded. As the byte `0x00` may also occur
within a token, the end of a corrupted block and the
start of the next block can't be found reliably by searching for `0x00`.
Instead, the reader searches for the next valid block by checking each
subsequent byte position as a candidate for a block header:

1. Check whether the header is plausible (e.g., format version 1, no
   reserved `ValueFmt`, no unknown critical extensions).
2. Parse the block from this position up to the `0x00` byte at the
   start of a token and check the CRC.
3. If the CRC is valid, continue reading the file normally after this
   block. Otherwise, continue with the next byte position.

The probability that a wrong candidate passes the CRC check is
negligible (about 2^-32). As blocks can be decoded independently, all
valid blocks after the corrupted one can be recovered.

### End of Written Data and Incomplete Blocks {#incomplete}

If the byte at the position of a block header is `0xFF`, the reader has
reached the end of the written data (e.g., erased flash memory).

If a file ends without the `0x00` byte and CRC of the last block (e.g.,
due to a power loss while writing), the last block is incomplete.
Readers MAY decode the samples of this block, but MUST treat them as
unverified.

If LiTS data is stored directly in flash memory without a file system,
the length of the written data is not known and an incomplete block is
followed by erased bytes (`0xFF`). As `0xFF` is a valid token (missing
value), readers SHOULD ignore trailing `0xFF` bytes of an incomplete
block before decoding it.

## Plain Framing (Messages) {#network}

Plain data contains one or more complete blocks without magic bytes and
checksums. Consecutive blocks are separated by the end-of-block byte
`0x00`. The last block ends with the end of the data, optionally
followed by a `0x00` byte:

~~~
[header | data] 0x00 [header | data] 0x00 ... [header | data] [0x00]
~~~

A message containing a single block therefore consists of the block only,
without any framing overhead. As the first byte of a block is never
`0x00`, decoders MUST reject plain data which is empty or in which an
end-of-block byte is followed by another `0x00` byte.

Plain framing has no protection against corruption. It MUST only be used
if the integrity of the data is ensured by other means, e.g., by the
message integrity code of LoRaWAN, the checksums of the transport
protocol or by DTLS or OSCORE for CoAP. Readers can't recover any blocks
after a corrupted one. If plain data is stored for later processing, it
SHOULD be converted to checked framing.

Senders choose the framing per message. A device may, for example, send
blocks from its flash memory in checked framing as they are stored, or
send live data in plain framing to minimize the payload size.

# Security Considerations

LiTS data is typically received from remote devices or read from files
and has to be treated as untrusted input. Decoders have to check all
lengths (of strings, header extensions and float payloads) against the
remaining data before accessing it, and limit varints to 10 bytes as
required in {{varint}}.

A single token of type A can describe up to 2^64 - 1 samples in only 10
bytes. Decoders which expand the samples into memory MUST limit the
number of samples they accept per block or process the samples
incrementally, so that a small block can't exhaust their memory. Similarly, the memory
needed for the string table is bounded by the block size (see
{{strings}}), so decoders SHOULD limit the accepted block size to what
they can process.

The search for the next valid block after a corrupted one
({{recovery}}) parses a candidate block at every byte position, so its
processing time can grow quadratically with the size of the corrupted
data. Readers MAY limit the maximum block size or the amount of data
they search.

The CRC-32 checksum only detects accidental corruption. It does not
protect against intentional modification, and LiTS itself provides
neither integrity protection nor confidentiality. If needed, they have
to be provided by the transport (e.g., DTLS or OSCORE for CoAP) or by
object security such as COSE.

# Privacy Considerations

Time series of measurements can reveal personal information, e.g., the
electricity consumption of a household reveals when its residents are
at home. The header extensions can contain a device ID, and the time zone
offset or time zone name reveal the approximate location of the device.
Encoders SHOULD omit metadata which is not needed by the recipient, and
the data SHOULD be encrypted if it is transmitted over untrusted
networks.

# IANA Considerations

This section is a proposal for the registrations needed by this
document and will be refined in future versions of this draft.

## Media Type {#media-type}

IANA is requested to register the media type `application/lits` in the
"Media Types" registry {{RFC6838}}. The content is a sequence of blocks
in checked framing ({{files}}) or plain framing ({{network}}), which
are distinguished by the first byte.

Type name:
: application

Subtype name:
: lits

Required parameters:
: N/A

Optional parameters:
: N/A

Encoding considerations:
: binary

Security considerations:
: See the Security Considerations section of RFCXXXX.

Interoperability considerations:
: N/A

Published specification:
: RFCXXXX

Applications that use this media type:
: Devices and applications in the Internet of Things which record or
  process time series of measurements.

Fragment identifier considerations:
: N/A

Additional information:
: Magic number(s): `4C 69 54 53` (ASCII "LiTS"), only present in checked
  framing
: File extension(s): .lits

Person and email address to contact for further information:
: Martin Jaeger

Intended usage:
: COMMON

Restrictions on usage:
: N/A

Author:
: Martin Jaeger

Change controller:
: IETF

## CoAP Content-Formats

IANA is requested to assign a CoAP Content-Format ID for the media type
`application/lits` in the "CoAP Content-Formats" registry
{{RFC7252}}, with an empty content coding and a reference to this
document. The value TBD1 is to be assigned.

## LiTS Header Extension Types

IANA is requested to create a new registry "LiTS Header Extension Types"
with the following registration procedures {{RFC8126}}:

| Range | Category | Registration Procedure |
|-------|----------|------------------------|
| `0x00` | end of extension list | Not available |
| `0x01` - `0x3F` | critical | Specification Required |
| `0x40` - `0x7F` | ancillary | Specification Required |
| `0x80` - `0xFF` | application-specific | Private Use |
{: title="Registration procedures for header extension types"}

Each entry contains the type, its category (critical or ancillary), a
description of the value and a reference. The initial contents are the
extensions defined in {{critical}} and {{ancillary}}.

# Implementation Status

This section records the status of known implementations of the
protocol defined by this specification at the time of posting of this
Internet-Draft, and is based on a proposal described in {{RFC7942}}.
The description of implementations in this section is intended to
assist the IETF in its decision processes in progressing drafts to
RFCs. Please note that the listing of any individual implementation
here does not imply endorsement by the IETF. Furthermore, no effort has
been spent to verify the information presented here that was supplied
by IETF contributors. This is not intended as, and must not be
construed to be, a catalog of available implementations or their
features. Readers are advised to note that other implementations may
exist.

RFC Editor: Please remove this section before publication.

The following implementations are available:

- {{LITS-RS}}: A reference implementation in Rust with encoder, decoder,
  file framing and a tool to convert between CSV and LiTS, covering the
  complete specification. It also contains a benchmark comparing LiTS
  with other compression methods on real and synthetic datasets.
- {{LITS-ZEPHYR}}: An encoder in C for microcontrollers as Zephyr RTOS
  module. It needs about 2.5 KB of flash memory and does not support
  strings yet.

Both implementations are checked against test vectors with reference
inputs and the expected output of the encoder, which ensure that they
create identical blocks.

--- back

# Example File {#example}

A temperature series with a resolution of 0.1 degrees Celsius, sampled
every 10 minutes with one missing value and one longer interval at the
end:

~~~
time         value
1700000000   23.1
1700000600   23.1
1700001200   23.1
1700001800   23.3
1700002400   (missing)
1700003000   23.2
1700003900   23.2
~~~

The file contains a single block with the name of the time series as
header extension (41 bytes in total, created by the reference
implementation):

~~~
4c 69 54 53     magic bytes "LiTS"

20              Ver = 1, TimeUnit = 0x00 (seconds)
81              TimeZone = -00:00 (local offset unknown), E = 1
7f              ValueFmt: integer, base-10 exponent -1
80 e2 cf aa 06  StartTime = 1700000000 (varint)
41 0b 74 65 6d 70 65 72 61 74 75 72 65
                extension 0x41 (name), 11 bytes: "temperature"
00              end of extension list

ae 0e           B t = 0:    value 231 (delta +231, zig-zag 462)
50 4b           C t = 600:  dd = +600 (zig-zag 1200), value unchanged
01              A t = 1200: repetition 1
84              B t = 1800: value 233 (delta +2)
ff              B t = 2400: value missing
81              B t = 3000: value 232 (delta -1 to last valid value)
58 25           C t = 3900: dd = +300 (zig-zag 600), value unchanged

00              end of block
65 0c d2 a3     CRC-32 0xa3d20c65 of the block (header and data)
~~~

The first sample has a relative timestamp of 0, which is equal to the
initial state (`dd = 0`), so it is stored as token of type B. Its
value is stored as delta to the initial value 0. The second sample
changes the interval from 0 to 600 s, which then stays constant until
the last sample.

# Change Log
{:numbered="false"}

RFC Editor: Please remove this section before publication.

## Not Yet Submitted
{:numbered="false"}

- Initial version.
