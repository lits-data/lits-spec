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
| Tag | Most significant bits of the first byte of an encoded item, which determine its meaning |
| Varint | Variable-length encoding of an integer, see {{varint}} |
| Critical / ancillary extension | Header extension which is required / not required to decode the data |
{: title="Terminology"}

# Overview {#overview}

The time-series data is divided into individual blocks. Each block has
its own header describing the data format, followed by the encoded
samples:

~~~
File    = "LiTS" [Block 0x00 CRC-32] [Block 0x00 CRC-32] ...
Message = Block
Block   = Header Sample Sample ...
Header  = 3 fixed bytes, StartTime (varint), [header extensions]
Sample  = Tag byte [varint continuation bytes] [value payload]
~~~

The samples are encoded relative to their predecessor:

- Timestamps are stored with delta-of-delta encoding: for data with a
  constant sampling interval, the stored number is 0.
- Values are stored as the difference (delta) to the previous value, or
  as XOR with the previous value for floating point numbers.
- Consecutive samples with a constant interval and an unchanged value
  are combined to a single run-length count.

If stored in a file, each block has its own checksum, allowing to
restore partial data from a corrupted file if some of the blocks are
invalid. If sent over a network, each message contains one block (see
{{framing}}). A complete annotated file is shown in {{example}}.

Note: The block size can be chosen during compression of the data
depending on available memory, latency and reliability requirements. A
block size of around 1 KiB seems feasible for many use cases. Larger
block sizes increase the overall compression, whereas smaller block
size allows to recover more data from corrupted files. If LiTS data is
directly sent over a network connection, one block should ideally fit
into one message (e.g., a single CoAP packet {{RFC7252}}). For live data
with slow sampling rate it may be preferable to use smaller block sizes
so that it does not take too long to fill up and send out one block of
data.

# Primitive Encodings

## Varint {#varint}

Unsigned integers of variable size are stored as varints in the same
way as in Protocol Buffers {{PROTOBUF}}: each byte contains 7 bits of
the integer, least significant group first, and bit 7 is the
continuation bit (set if another byte follows).

Varints MUST always be encoded with the minimum number of bytes (i.e.,
the last byte MUST NOT have all payload bits zero, except if the entire
varint is a single byte). This guarantees that each value has exactly
one encoding and that the special single-byte codes described below are
unambiguous. Decoders MUST reject a block with a varint which is not
encoded with the minimum number of bytes.

All varints in this specification contain unsigned 64-bit integers, so
a varint has at most 10 bytes. Decoders MUST reject a block with a
varint that does not fit into 64 bits.

Within encoded samples, the first bits of a varint are stored in the
tag byte, see {{tag-byte}}.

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

## Byte Order

Multi-byte values with a fixed size (the bytes of floating point values
and the CRC) are stored in little-endian order (least significant byte
first), independent of the byte order of the machine.

Note: Little-endian is used instead of the big-endian "network byte
order" for consistency with the rest of the format, which always stores
the least significant part first (varints and packed groups).
Additionally, most microcontrollers and computers are little-endian, so
the values can be copied from memory without conversion.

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

The versions 0 and 7 are reserved and will not be used. This way, the
first byte of a block is never `0x00` or `0xFF`, so that zero-initialized
memory or erased flash can't be mistaken for a block.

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
| `0x19` | 10^-25 seconds |
| `0x1A` | minute |
| `0x1B` | hour |
| `0x1C` | day |
| `0x1D` | week |
| `0x1E` | month |
| `0x1F` | year |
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
timestamps start at 0. Knowing the start of each block from its header
also allows to find the blocks of a certain time range without decoding
the data.

## Time Zone (TimeZone) {#time-zone}

The 7-bit `TimeZone` field specifies whether the timestamps are
absolute or relative and, for absolute time, the local UTC offset at
the location where the data was recorded. The field is a signed integer
in two's complement (range -64 to 63) with the following meaning:

| Value | Meaning |
|-------|---------|
| -64 (`0b1000000`) | relative time (counted from the beginning of the measurement) |
| -63 (`0b1000001`) | absolute time, local time unknown |
| -62 to 63 | absolute time, UTC offset in steps of 15 minutes |
{: title="TimeZone values"}

The UTC offset in minutes is `TimeZone * 15`, e.g., `0` for UTC, `4` for
+01:00, `23` for +05:45 or `-20` for -05:00. This covers all offsets in
use (currently -12:00 to +14:00).

The value -63 has the same meaning as the offset `-00:00` in
{{Section 4.3 of RFC3339}}: the timestamps are in UTC, but the local
offset is unknown. The values -64 and -63 are not needed for regular
offsets, as they would correspond to -16:00 and -15:45. Note that UTC
(`0`) is a regular offset, meaning that the local time is UTC.

For units from seconds up to hours, the offset is metadata that allows
to determine the local time of a sample. For calendar units, the offset
defines the boundaries of the periods (e.g., a day starts at local
midnight) and is needed to convert the period to UTC.

A fixed offset can't describe daylight saving time (DST) changes. For
units from seconds up to hours, the offset applies to the entire block
and a new block MUST be started if the local offset changes (see
{{encoder}}). For calendar units, a single block typically spans DST
changes (e.g., monthly data for a year). In this case, the field
contains the offset valid at `StartTime` and decoders MAY use it as an
approximation when converting to UTC. The period indices themselves are
unaffected, as they are already counted in local time. The exact local
calendar can be described with the optional time zone name header
extension ({{ancillary}}), which contains a name of the time zone
database {{RFC6557}} (e.g., `Europe/Berlin`).

## Value Format (ValueFmt) {#value-format}

The value format is specified by the `ValueFmt` byte. The most
significant bits select between scaled integers with a base-2 or a
base-10 exponent and other formats:

| Bits | Format |
|------|--------|
| `1xxxxxxx` | integer, x: base-2 exponent (7-bit two's complement, -64 to 63) |
| `01xxxxxx` | integer, x: base-10 exponent (6-bit two's complement, -32 to 31) |
| `00xxxxxx` | other formats, x: format according to {{other-formats}} |
{: title="Value format classes"}

| Code | Format |
|------|--------|
| `0x00` | invalid |
| `0x01` | Boolean |
| `0x02` | UTF-8 string {{RFC3629}} |
| `0x03` | float (binary32 of {{IEEE754}}) |
| `0x04` | double (binary64 of {{IEEE754}}) |
| `0x05` - `0x3F` | reserved |
{: #other-formats title="Other value formats"}

The value `0x00` is invalid, so that a header from zero-initialized
memory is rejected. Decoders MUST reject a block with an invalid or
reserved value format.

For integers, the actual value is the stored integer multiplied by the
scaling factor `2^x` or `10^x`.

As an example, `0x7F` specifies a base-10 exponent of `-1`, so the
scaling factor is `10^-1 = 0.1`. A temperature value of 23.1 degrees
Celsius would be stored as `231`.

Integers can be compressed much more efficiently than floating point
numbers, whose bit patterns change in many bits even for small changes
of the value. Therefore, floating point values SHOULD be stored as
scaled integers if their resolution is known.

Integers without scaling can be stored with either exponent 0 (`0x40` or
`0x80`). Encoders SHOULD use `0x40`.

The integer values are signed 64-bit integers. The exact difference of
two such values may need 65 bits, so deltas are calculated with two's
complement wrap-around arithmetic (modulo 2^64): the encoder calculates
`delta = v[k] - v[k-1]` and the decoder `v[k] = v[k-1] + delta`, both
truncated to 64 bits. This way, each delta fits into a signed 64-bit
integer, which is then zig-zag encoded into an unsigned 64-bit integer
(varint with at most 10 bytes), and the decoder still restores the
exact value.

Example: For `v[k-1] = -2^63` and `v[k] = 2^63 - 1`, the exact difference
`2^64 - 1` wraps around to the delta `-1` (zig-zag encoded `1`, stored in
a single byte). The decoder calculates `-2^63 + (-1)`, which wraps
around to `2^63 - 1`.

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

Bit 6 of the type marks an extension as *critical*. Critical extensions
may change the encoding or the interpretation of the data (e.g., an
additional scaling factor). Decoders MUST reject a block if it contains
an unknown critical extension. All other extensions are *ancillary*:
they contain metadata only and decoders MUST skip them if the type is
unknown, using the length field.

Bit 7 of the type marks an extension as application-specific. These
types are not defined by this specification.

| Type | Category |
|------|----------|
| `0x00` | end of extension list |
| `0x01` - `0x3F` | ancillary |
| `0x40` - `0x7F` | critical |
| `0x80` - `0xBF` | application-specific, ancillary |
| `0xC0` - `0xFF` | application-specific, critical |
{: title="Extension type ranges"}

### Ancillary Extensions {#ancillary}

The following ancillary extension types are defined (all values are
UTF-8 strings without terminating zero byte):

| Type | Content | Example |
|------|---------|---------|
| `0x01` | name of the time series | `BatVoltage` |
| `0x02` | unit of the values | `V` or `Cel` |
| `0x03` | device ID | |
| `0x04` | time zone name | `Europe/Berlin` |
| `0x05` | channel names for vectors | `x,y,z` |
{: title="Ancillary extensions"}

The unit is an arbitrary string. To simplify the exchange of data with
other systems, it is RECOMMENDED to use the unit names of the SenML
units registry {{SENML-UNITS}} (e.g., "V", "A", "Cel", "W" or "kWh")
where possible.

For vectors ({{vectors}}), the name extension `0x01` contains the name
of the entire time series (e.g., "Acceleration"). Additionally, the
channels can optionally be named with the extension `0x05`, which
contains the names of all channels in the order of the channels,
separated by commas. Channel names MUST NOT contain commas. If the
channel names are not specified, the channels are identified by their
index (starting from 0). The unit applies to all channels.

Ancillary extensions contain metadata of the entire time series. To
save space, encoders MAY store them only in the first block of a file
or omit them entirely if the metadata is known by other means (e.g.,
from the file name or the CoAP resource). Encoders MAY repeat them in
subsequent blocks, so that the metadata can still be recovered if the
first block is corrupted. If an ancillary extension is contained in
multiple blocks of the same time series, it MUST have the same value in
all blocks.

### Critical Extensions {#critical}

The following critical extension types are defined:

| Type | Content |
|------|---------|
| `0x40` | number of channels for vectors ({{vectors}}), unsigned varint, at least 2 |
{: title="Critical extensions"}

All other types up to `0x7F` are reserved.

The value of the extension `0x40` MUST consist of exactly one varint. A
single channel is specified by omitting the extension, so that each
block has only one encoding. Decoders MUST reject a block with a channel
count of 0 or 1 or with additional bytes in the value.

Critical extensions are required to decode the data, so they MUST be
contained in every block where they apply. This keeps each block
decodable on its own, e.g., if the blocks are sent as separate messages
or if the first block of a file is corrupted.

# Sample Encoding

## Encoding State {#state}

Timestamps are stored with delta-of-delta encoding (as in {{GORILLA}}).
Integer values are stored as the difference (delta) to the previous
value, floating point values as XOR with the previous value and strings
either completely or as reference to a previous string. Encoder and
decoder therefore keep the following state:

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
of how it is encoded. Samples without a timestamp tag (RLE counts,
values and packed groups at constant interval) have `dd[k] = 0`, i.e.,
they follow at the interval of the previous sample. After a timestamp
tag `010Ctttt` or `011Ctttt`, the changed interval therefore applies to
all following samples until the next timestamp tag.

As timestamps are strictly increasing within a block (see
{{encoder}}), the time interval `d[k]` of every sample except the first
one of the block is greater than 0. Decoders MUST reject a block with an
interval of 0 or less.

At the beginning of each block, the complete state is set to zero
(previous timestamp 0, previous interval 0, previous value 0 or all-zero
bit pattern for floats, empty string for strings). Hence, no special
encoding is needed for the first sample: its timestamp is stored as
delta-of-delta vs. 0, i.e., the relative timestamp itself (normally 0,
see {{start-time}}), and its value is stored as delta vs. 0, i.e., the
value itself. As the state is reset in every block, each block can be
decoded independently of the others.

Example for a series sampled every 10 s starting at the absolute time
`1700000000`: the header contains `StartTime = 1700000000`, the relative
timestamps are `0, 10, 20, 30, ...` and the stored delta-of-deltas are
`0, 10, 0, 0, ...`.

## Tag Byte {#tag-byte}

Each encoded sample starts with a tag byte. The tag occupies the most
significant bits of this byte, the remaining lower bits contain the
beginning of a varint:

- In the tag byte, the most significant bit of the bits following the
  tag is the continuation bit `C`. The remaining lower bits contain the
  least significant bits of the varint.
- If `C` is set, another byte follows. In all following bytes, bit 7 is
  the continuation bit and bits 0-6 contain the next 7 bits of the
  varint (same as a regular varint, see {{varint}}).

The minimum-length rule for varints also applies to varints starting in
the tag byte.

Example: An integer delta of 32 is zig-zag encoded to 64
(`0b10_00000`). The lower 5 bits (`0`) are stored in the tag byte with
the continuation bit set, the remaining bits (`2`) in the following
byte:

~~~
10100000 00000010
~~~

The meaning of a tag depends on the value format from the header.
{{tags}} lists all tags with the number of payload bits in the tag byte
and the range of values which can be stored without additional bytes.

| Tag byte | Meaning | Value formats | Payload bits | Range | Section |
|----------|---------|---------------|--------------|-------|---------|
| `00000000` | end of block (files only) | all | - | - | {{end-of-block}} |
| `00Cnnnnn` | RLE count | all | 5 | 1 to 31 | {{rle}} |
| `010Ctttt` | time changed, value unchanged | all | 4 | -8 to 7 | {{time-only}} |
| `011Ctttt` | time changed, value follows | all | 4 | -8 to 7 | {{time-value}} |
| `10Cxxxxx` | value delta | integer, Boolean | 5 | -16 to 15 | {{integers}} |
| `11bbbbbb` | packed group (b < 63) | integer, Boolean | 6 (fixed) | - | {{packed}} |
| `11111111` | missing value | integer, Boolean | - | - | {{missing}} |
| `1yyyzzzz` | XOR'ed value | float, double | 7 (fixed) | - | {{floats}} |
| `10Cxxxxx` | string length | string | 5 | 0 to 31 | {{strings}} |
| `11Cxxxxx` | string reference | string | 5 | 0 to 31 | {{strings}} |
{: #tags title="Tags"}

The value tags of all formats start with bit 7 set. This is no
conflict, as the value format is known from the header.

## Timestamps {#timestamps}

Depending on whether the time interval is constant and the value
unchanged, a sample is encoded in one of four ways:

| | value unchanged | value changed |
|-|-----------------|---------------|
| interval constant | RLE count `00Cnnnnn` (least space-consuming) | value only (second-least space-consuming) |
| interval changed | `010Ctttt` | `011Ctttt` followed by the value |
{: title="Encoding of samples"}

### Constant Interval, Value Unchanged (RLE) {#rle}

~~~
00Cnnnnn
n: unsigned varint specifying number of subsequent same samples
~~~

The count is always at least 1, so the byte `0x00` never occurs as a tag
and can be used as the end-of-block marker ({{end-of-block}}). An RLE
count of 0 can't occur in a valid block: its minimal encoding is the
end-of-block marker `0x00` and longer encodings (e.g., `0x20 0x00`) are
rejected as non-minimal varints.

RLE is used to store the number of same samples. This allows to store
slowly changing values or simple Boolean on/off states very
efficiently. Even strings like the commit hash of the firmware of a
device can be stored as a time series, only consuming a few bytes for
every "event" (change of firmware in this case).

### Constant Interval, Value Changed

The value is stored directly, without a timestamp tag, using the
encoding of the value format (see {{integers}}, {{floats}} and
{{strings}}).

### Interval Changed, Value Unchanged {#time-only}

In this case, only the delta-of-delta of the timestamp is stored:

~~~
010Ctttt [Cttttttt ...]
t: zig-zag varint containing delta-of-delta for timestamp
~~~

### Interval Changed, Value Follows {#time-value}

This case allows only little compression. The delta-of-delta of the
timestamp is followed by the value, encoded as in the constant interval
case. For example for integers:

~~~
011Ctttt [Cttttttt ...] 10Cxxxxx [Cxxxxxxx ...]
t: zig-zag varint containing delta-of-delta for timestamp
x: zig-zag varint containing delta for value
~~~

or for floats:

~~~
011Ctttt [Cttttttt ...] 1yyyzzzz xxxxxxxx ...
~~~

A packed group ({{packed}}) or a missing value ({{missing}}) MAY also
follow the timestamp. Decoders MUST reject a block if the byte after the
timestamp is not a value tag (i.e., bit 7 is not set).

## Integer Values {#integers}

Integer values are stored as the delta to the previous value.

~~~
10Cxxxxx [Cxxxxxxx ...]
x: zig-zag varint containing delta for value
~~~

Note: Delta-of-delta encoding is not used for values, because for noisy
measurements it increases the magnitude of the stored numbers (the
variance of the delta-of-delta of uncorrelated noise is three times the
variance of the delta).

### Packed Groups {#packed}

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

A packed group MAY also follow a timestamp tag `011Ctttt`. In this case,
the changed timestamp applies to the first sample of the group and the
remaining 7 samples follow at the new constant interval:

~~~
011Ctttt [Cttttttt ...] 11bbbbbb pppppppp ...
~~~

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

Encoded individually, the same samples would need 8 bytes.

Packed groups can't contain missing values. The encoder decides for
each group whether packing or encoding the samples individually needs
less space. Typically, packing is beneficial if most samples of the
group change, whereas unchanged values are stored more efficiently with
RLE. Packed groups are only used for integers and Booleans.

### Booleans {#booleans}

Boolean values are stored like integers with `false = 0` and `true = 1`.
So a change from `false` to `true` is stored as delta `+1` (`0x82`) and a
change from `true` to `false` as delta `-1` (`0x81`). Decoders MUST
reject a block if a delta results in a value other than 0 or 1.

## Floating Point Values {#floats}

Floating point values are XOR'ed with the previous value (as in
{{GORILLA}}, where the XOR is the floating-point equivalent of the
delta) and afterwards only the bytes between the leading and trailing
zero bytes are stored:

~~~
1yyyzzzz xxxxxxxx ...
y: number of leading 0-bytes after XOR
z: number of trailing 0-bytes after XOR
x: remaining bytes of the XOR'ed value
~~~

For the XOR operation, the {{IEEE754}} bit pattern of the value is
interpreted as an unsigned integer (32 bit for float, 64 bit for
double). Leading zero bytes are the most significant bytes of this
integer, trailing zero bytes the least significant bytes. The remaining
bytes are stored in little-endian order (least significant byte first),
independent of the byte order of the machine. The remaining bytes may
contain zero bytes themselves, only leading and trailing zero bytes are
omitted.

At least one byte remains, as an XOR result of 0 (unchanged value) is
stored with RLE instead. Therefore, the sum of leading and trailing zero
bytes MUST be less than the size of the value (4 for float, 8 for
double). Decoders MUST reject a block with a larger sum.

Example: The XOR result `0x00123400` of two floats has 1 leading and 1
trailing zero byte, so it is stored as

~~~
10010001 00110100 00010010
~~~

## Strings {#strings}

For UTF-8 strings, the first byte(s) store the length of the string,
followed by the actual string:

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

Decoders MUST reject a block with a string which is not valid UTF-8 or
with a reference to a number which is not yet contained in the string
table.

Note: The size of the string table is not limited explicitly, but it is
bounded by the block size, as each entry needs at least 2 bytes in the
block. A decoder with little memory can store the entries as references
to the positions of the strings in the block instead of copying them.

## Missing Values {#missing}

A sample may have a timestamp but no valid value, e.g., if a sensor
could not be read. For integer and Boolean values, the single byte
`0xFF` in place of a value marks the sample as missing ("NaN"). With a
constant time interval, the sample is stored as

~~~
11111111
~~~

and with a changed time interval as

~~~
011Ctttt [Cttttttt ...] 11111111
t: zig-zag varint containing delta-of-delta for timestamp
~~~

A missing value does not change the stored previous value `v[k-1]`: the
next valid value is stored as delta to the last valid value. RLE counts
and the tag `010Ctttt` ("value unchanged") repeat the previous sample
including its missing state, so a sensor outage of several samples
only needs a few bytes, e.g., `0xFF 0x05` for six consecutive missing
samples at constant interval. The next valid value ends the missing
state.

If the next valid value is equal to the last valid value, it is stored
with a delta of 0 (`0x80`). Example for the values `5, missing, missing,
5, 5` at constant interval:

~~~
10001010   value 5 (delta +5)
11111111   value missing
00000001   RLE 1: value still missing
10000000   value 5 again (delta 0 to the last valid value)
00000001   RLE 1: value unchanged
~~~

For valid values, a delta of 0 is equivalent to an RLE count of 1.
Encoders SHOULD use RLE in this case, but decoders MUST accept both.

For strings, `0x80` is the empty string (length 0), which also serves as
the missing value, i.e., an empty string and a missing string are
considered the same. As the string state is reset to the empty string
at the beginning of each block, a block starts in the missing state for
strings.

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
extension `0x40` ({{critical}}). Without this extension, a block
contains a single channel (`N = 1`), as described in the previous
sections. The extension is only used for `N >= 2`. All channels have the
same value format and scaling factor.

The values of a vector are stored in the order of the channels,
followed by the values of the next vector:

~~~
v0[0] v1[0] ... vN-1[0] v0[1] v1[1] ... vN-1[1] v0[2] ...
~~~

Each value is encoded with the same tags as for a single channel, with
the following rules:

- Each channel has its own previous value `v[k-1]` in the encoding
  state. A delta (or XOR for floats) always refers to the previous value
  of the same channel, not to the previous value in the stream. Within
  one block, all channels share the same string table.
- The timestamp and the time interval exist only once for all channels.
  The tags with a changed timestamp (`010Ctttt` and `011Ctttt`) are only
  allowed for the first channel and apply to the entire vector. Decoders
  MUST reject a block with a timestamp tag at the position of another
  channel.
- All other tags refer to individual values, which are counted in the
  order of the stream. RLE (`00Cnnnnn`) counts the number of subsequent
  values in the stream which are unchanged, where each value is compared
  with the previous value of its own channel (same as for deltas). An
  RLE run MAY continue from one vector into the next one if the time
  interval is constant. A missing value (e.g., the marker `0xFF` for
  integers) only refers to the value of a single channel. A packed group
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
00000011   RLE 3: z[0], x[1] and y[1] unchanged
10000010   z[1]: delta +1
00000011   RLE 3: x[2], y[2] and z[2] unchanged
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
started (see {{encoder}}) and its `StartTime` may be earlier than the
last timestamp of the previous block. Readers MUST NOT assume that the
blocks of a time series are sorted by time or that their time ranges
don't overlap.

# Framing {#framing}

## End of Block {#end-of-block}

The end of the data of a block is determined by the medium:

- In files, the data is terminated by a byte `0x00` at the position of
  the next tag, followed by a checksum (see {{files}}).
- If sent over a network, the data ends with the end of the message
  payload (see {{network}}).

The byte `0x00` may occur within the payload of a sample (e.g., in the
bytes of a float, a string or a packed group). It only marks the end of
the block at the position of a tag, which never contains `0x00`
otherwise.

Decoders MUST reject a block which ends within the header or within a
sample (except for incomplete blocks in files, see {{incomplete}}).

## Storage in Files {#files}

The file name SHOULD end with `.lits` and contain the name of the time
series, e.g., `node-id/BatVoltage_V.lits`.

A file contains the magic bytes, followed by one or more blocks of the
same time series:

~~~
"LiTS" [header | data | 0x00 | CRC] [header | data | 0x00 | CRC] ...
~~~

Each block ends with a byte `0x00` followed by a CRC-32 checksum (the
32-bit frame check sequence of {{ISO3309}}, as used in Ethernet, ZIP and
PNG) of the block data incl. the block header, but without the ending
zero byte. The checksum is stored in little-endian byte order.

### Magic Bytes

~~~
4c 69 54 53 = "LiTS"
~~~

The magic bytes are only used for files and not if the LiTS data is
wrapped in the payload of other protocols where the payload format is
determined by other means.

### Reading a File

A reader processes a file as follows:

1. Read and check the magic bytes. The first block header follows
   immediately.
2. Read the block header: the three fixed bytes, `StartTime` and the
   header extensions (if `E` is set).
3. Read the tags of the data one after the other and decode each tag
   together with its payload.
4. If the byte at the position of a tag is `0x00`, the data of the block
   is complete. The following 4 bytes contain the CRC.
5. Check the CRC. The next byte is the first byte of the next block
   header (continue with step 2) or the end of the file.

### Recovery of Corrupted Files {#recovery}

If a block is corrupted (i.e., the CRC check fails or the block can't be
parsed), its data MUST be discarded. As the byte `0x00` may also occur
within the payload of a sample, the end of a corrupted block and the
start of the next block can't be found reliably by searching for `0x00`.
Instead, the reader searches for the next valid block by checking each
subsequent byte position as a candidate for a block header:

1. Check whether the header is plausible (e.g., format version 1, no
   invalid or reserved `ValueFmt`, no unknown critical extensions).
2. Parse the block from this position up to the `0x00` byte at a tag
   position and check the CRC.
3. If the CRC is valid, continue reading the file normally after this
   block. Otherwise, continue with the next byte position.

The probability that a wrong candidate passes the CRC check is
negligible (about 2^-32). As blocks can be decoded independently, all
valid blocks after the corrupted one can be recovered.

### End of Written Data and Incomplete Blocks {#incomplete}

If the byte at the position of a block header is `0xFF`, the reader has
reached the end of the written data (e.g., erased flash memory). As the
format versions 0 and 7 are reserved, a block header never starts with
`0xFF`.

If a file ends without the `0x00` byte and CRC of the last block (e.g.,
due to a power loss while writing), the last block is incomplete.
Readers MAY decode the samples of this block, but MUST treat them as
unverified.

If LiTS data is stored directly in flash memory without a file system,
the length of the written data is not known and an incomplete block is
followed by erased bytes (`0xFF`). As `0xFF` is a valid tag, readers
SHOULD ignore trailing `0xFF` bytes of an incomplete block before
decoding it.

## Transmission over Networks {#network}

If LiTS data is sent over a network (e.g., as CoAP payload), each
message contains exactly one complete block. The data of the block ends
with the end of the payload, so neither the `0x00` byte nor the CRC are
added. The integrity of the data is ensured by the network protocol. As
the end of the block is given by the payload, a byte `0x00` at the
position of a tag is invalid and decoders MUST reject the block.

The magic bytes are not used, as the payload format is determined by
the protocol (e.g., the CoAP Content-Format).

# Encoder Requirements {#encoder}

If a value with the same timestamp is received more than once, only the
first value is kept and following values are discarded.

Note: Keeping the first value is easier to implement than keeping the
last one.

Timestamps MUST be strictly increasing, i.e., each timestamp MUST be
greater than the previous one. If the clock of the device goes
backwards (e.g., after a time synchronization or a correction of the
real-time clock), the encoder MUST finish the current block and start a
new one.

The timestamps relative to `StartTime` and the time intervals are
signed 64-bit integers. If a timestamp is more than `2^63 - 1` after the
`StartTime` of the current block, the encoder MUST start a new block.

For absolute timestamps in units from seconds up to hours, a new block
MUST be started if the local UTC offset changes (e.g., at DST changes),
so that the `TimeZone` field of each block is valid for all of its
samples.

Before a block is finished, a pending RLE count MUST be written, so that
the last unchanged samples are not lost.

For vectors, a block MUST only be finished after a complete vector.

Further requirements and recommendations for encoders are given in the
respective sections:

- Varints MUST use the minimum number of bytes ({{varint}}).
- `StartTime` SHOULD be the timestamp of the first sample
  ({{start-time}}).
- Unscaled integers SHOULD use `ValueFmt` `0x40` ({{value-format}}).
- Critical extensions MUST be contained in every block, ancillary
  extensions MUST have the same value in all blocks ({{extensions}}).
- Unchanged valid values SHOULD be stored with RLE instead of a delta
  of 0 ({{missing}}).
- Strings already in the string table SHOULD be referenced
  ({{strings}}).
- NaN SHOULD use the canonical quiet NaN bit pattern ({{missing}}).

# Decoder Requirements {#decoder}

The following list summarizes the requirements for decoders, which are
specified in the respective sections.

Decoders MUST reject a block with:

- a format version other than 1 ({{version}})
- an invalid or reserved `ValueFmt` ({{value-format}})
- an unknown critical extension ({{extensions}})
- a channel count of 0 or 1 or an invalid value of the channel count
  extension ({{critical}})
- a varint which does not fit into 64 bits or is not encoded with the
  minimum number of bytes ({{varint}})
- a time interval of 0 or less for any sample except the first one
  ({{state}})
- a byte after a timestamp tag `011Ctttt` which is not a value tag
  ({{time-value}})
- a Boolean delta which results in a value other than 0 or 1
  ({{booleans}})
- a float with a sum of leading and trailing zero bytes which is not
  less than the size of the value ({{floats}})
- a string which is not valid UTF-8 or a reference to a string number
  which is not in the string table ({{strings}})
- a timestamp tag at the position of a channel other than the first
  one, or an incomplete vector at the end ({{vectors}})
- data which ends within the header or a sample ({{end-of-block}})
- a byte `0x00` at the position of a tag in a network message
  ({{network}})

In addition, decoders:

- MUST skip unknown ancillary extensions ({{extensions}})
- MUST accept both a delta of 0 and an RLE count of 1 for unchanged
  values ({{missing}})
- MUST NOT assume that the blocks of a time series are sorted by time or
  non-overlapping ({{sequences}})
- MUST discard the data of corrupted blocks and MUST treat the samples
  of an incomplete last block as unverified ({{files}})

# Security Considerations

LiTS data is typically received from remote devices or read from files
and has to be treated as untrusted input. Decoders have to check all
lengths (of strings, header extensions and float payloads) against the
remaining data before accessing it, and limit varints to 10 bytes as
required in {{varint}}.

A single RLE count can describe up to 2^64 - 1 samples in only 10 bytes.
Decoders which expand the samples into memory MUST limit the number of
samples they accept per block or process the samples incrementally, so
that a small block can't exhaust their memory. Similarly, the memory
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

## Media Types

IANA is requested to register the following media types in the
"Media Types" registry {{RFC6838}}:

- `application/lits` for LiTS files ({{files}}), starting with the magic
  bytes and with checksums after each block
- `application/lits-block` for a single block without magic bytes and
  checksum, as used in network messages ({{network}})

Template for `application/lits` (the template for
`application/lits-block` is identical, except for the magic number and
file extension, which are not applicable):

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
: Magic number(s): `4C 69 54 53` (ASCII "LiTS")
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
`application/lits-block` in the "CoAP Content-Formats" registry
{{RFC7252}}, with an empty content coding and a reference to this
document. The value TBD1 is to be assigned.

## LiTS Header Extension Types

IANA is requested to create a new registry "LiTS Header Extension Types"
with the following registration procedures {{RFC8126}}:

| Range | Category | Registration Procedure |
|-------|----------|------------------------|
| `0x00` | end of extension list | Not available |
| `0x01` - `0x3F` | ancillary | Specification Required |
| `0x40` - `0x7F` | critical | Specification Required |
| `0x80` - `0xFF` | application-specific | Private Use |
{: title="Registration procedures for header extension types"}

Each entry contains the type, its category (ancillary or critical), a
description of the value and a reference. The initial contents are the
extensions defined in {{ancillary}} and {{critical}}.

## LiTS Value Formats

IANA is requested to create a new registry "LiTS Value Formats" for the
codes of the "other formats" in {{value-format}}. The codes `0x05` to
`0x3F` are assigned with the registration procedure "Specification
Required" {{RFC8126}}. The initial contents are the codes defined in
{{other-formats}}, with `0x00` marked as not available.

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
83              TimeZone = -63 (local time unknown), E = 1
7f              ValueFmt: integer, base-10 exponent -1
80 e2 cf aa 06  StartTime = 1700000000 (varint)
01 0b 74 65 6d 70 65 72 61 74 75 72 65
                extension 0x01 (name), 11 bytes: "temperature"
00              end of extension list

ae 0e           t = 0:    value 231 (delta +231, zig-zag 462)
50 4b           t = 600:  dd = +600 (zig-zag 1200), value unchanged
01              t = 1200: RLE 1, interval and value unchanged
84              t = 1800: value 233 (delta +2)
ff              t = 2400: value missing
81              t = 3000: value 232 (delta -1 to last valid value)
58 25           t = 3900: dd = +300 (zig-zag 600), value unchanged

00              end of block
72 27 c1 98     CRC-32 0x98c12772 of the block (header and data)
~~~

The first sample has a relative timestamp of 0, which is equal to the
initial state (`dd = 0`), so it is stored without a timestamp tag. Its
value is stored as delta to the initial value 0. The second sample
changes the interval from 0 to 600 s, which then stays constant until
the last sample.

# Change Log
{:numbered="false"}

RFC Editor: Please remove this section before publication.

## Not Yet Submitted
{:numbered="false"}

- Initial version.
