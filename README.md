# Loam

[Protocol Buffers](https://protobuf.dev) for Cave: the binary wire format,
`.proto` schemas (proto2, proto3 and edition 2023), dynamic messages, the
proto3 JSON mapping, the text format, and a code generator that writes
Cave structs with encode and decode functions.

There are three layers, each usable without the ones above it:

- **Wire format**, no schema needed: functions that append varints, fixed
  values and whole fields to a buffer (with length backpatching for nested
  messages), and a reader that walks a buffer field by field with typed
  errors.
- **Schemas and dynamic messages**: a `.proto` parser that builds a
  descriptor arena, and a message tree that is decoded, built, merged,
  compared and encoded against it, and converted to and from JSON and the
  text format.
- **Generated code**: `generate_cave` (and the `protoc-cave` example around
  it) writes a Cave module with one struct per message, which encodes and
  decodes with the wire layer alone.

The output of every layer was compared with libprotobuf 31.1 (C++) on
thousands of random messages, byte for byte and character for character
(see [Tests and cross-checks](#tests-and-cross-checks)).

## Using it

Depend on the package by its source root in your application's
`quarry.manifest`:

```
entry:src/main.cave
dep:loam=../loam/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

Call the functions by their qualified names (`loam::decode`). Import a type
only to write its name: `use loam::Schema` for a function parameter, `use
loam::ErrorKind` to name a variant. Loam uses only `std`. It was
developed and tested with `cave 0.1.0-beta.1 (commit d50b35b9f8dd)`.

## Guide

### The wire format

`append_*_field` writes a tag and a value; `begin_len` and `end_len` wrap a
sub-message whose length is not known in advance. `next_field` reads one
field at a time; a field with `number` 0 marks the end. Length-delimited
payloads and group contents are spans of the input (`start`, `end`), read
with `field_bytes`, `field_string` or a nested reader from `enter`.

```cave
fn main() -> i32 {
    // Field 1 = 150, field 2 = "testing", field 3 = a sub-message {1: 7}.
    var out: bytes = seq_new()
    loam::append_varint_field(&mut out, 1, 150)
    loam::append_string_field(&mut out, 2, "testing")
    let mark = loam::begin_len(&mut out, 3)      // length filled in later
    loam::append_varint_field(&mut out, 1, 7)
    loam::end_len(&mut out, mark)
    print(len(out))                              // 16

    // Walk the fields back without a schema.
    var r = loam::reader(&out)
    while true {
        match loam::next_field(&mut r, &out) {
            Ok(f) => {
                if f.number == 0 {
                    break                        // end of input
                }
                if f.wire_type == loam::wire_varint() {
                    print(f.value)               // 150
                } else if loam::field_text_eq(&out, f, "testing") {
                    print(f.end - f.start)       // 7
                } else {
                    // A sub-message: read its payload with a nested reader.
                    match loam::enter(&r, &out, f) {
                        Ok(sub) => {
                            var r2 = sub
                            match loam::next_field(&mut r2, &out) {
                                Ok(g) => { print(g.value) }      // 7
                                Err(e) => { return 1 }
                            }
                        }
                        Err(e) => { return 1 }
                    }
                }
            }
            Err(e) => {
                var msg: bytes = seq_new()
                loam::append_error(&mut msg, &e)
                return 1
            }
        }
    }
    return 0
}
```

Errors are values of `Error`: a `kind`, the byte `offset` (or line and
column for text input), and a short description. `append_error` formats one.

```cave
fn main() -> i32 {
    // A length that runs past the end of the input.
    let bad = std::bytes_from_str("\x12\x09abc")
    var r = loam::reader(&bad)
    match loam::next_field(&mut r, &bad) {
        Ok(f) => { return 1 }
        Err(e) => {
            var msg: bytes = seq_new()
            loam::append_error(&mut msg, &e)
            push(msg, '\n')
            let w = fs::write_all(1, &msg)   // Truncated at offset 1: length past the end
            print(e.offset)                  // 1, where the length is
        }
    }
    return 0
}
```

#### How values are held

Every integer is an `i64`, and every float an `f64`:

| .proto type | Held as |
|---|---|
| `int32`, `sint32`, `sfixed32`, enums | the value, -2^31 .. 2^31 - 1 (`as_int32` reduces a wire value) |
| `uint32`, `fixed32` | the value, 0 .. 2^32 - 1 (`as_uint32`) |
| `int64`, `sint64`, `sfixed64` | the value |
| `uint64`, `fixed64` | the 64-bit pattern: 2^63 and above are negative (`append_u64_decimal` prints one) |
| `bool` | `bool`, or 0 and 1 where an integer is asked for |
| `float` | an `f64` holding a binary32 value exactly (`round_to_f32`, `f32_to_bits`) |
| `double` | `f64` |
| `string`, `bytes` | `bytes` |

`zigzag32`, `zigzag64` and their inverses convert sint values;
`f64_to_bits` and its relatives convert floats to and from their bit
patterns, which Cave has no built-in for.

### Schemas

`parse_schema` parses and links one file. For several files, call
`add_file` for each, under the name the others import it by, then `link`.
Imports of the well-known types (`google/protobuf/timestamp.proto`,
`duration`, `any`, `empty`, `field_mask`, `struct`, `wrappers`) are built
in.

```cave
use std::Result

fn main() -> i32 {
    var s = loam::schema_new()
    let a = std::bytes_from_str("syntax = \"proto3\"; package geo; message Point { double x = 1; double y = 2; }")
    let b = std::bytes_from_str("syntax = \"proto3\"; import \"geo/point.proto\"; message Path { repeated geo.Point points = 1; }")
    let an = std::bytes_from_str("geo/point.proto")
    let bn = std::bytes_from_str("path.proto")
    match loam::add_file(&mut s, &an, &a) {
        Ok(f) => { }
        Err(e) => { return 1 }
    }
    match loam::add_file(&mut s, &bn, &b) {
        Ok(f) => { }
        Err(e) => { return 1 }
    }
    match loam::link(&mut s) {
        Ok(n) => { print(loam::find_message_str(&s, "geo.Point") >= 0) }   // true
        Err(e) => { return 1 }
    }

    // Errors carry the file, line and column.
    let bad = std::bytes_from_str("syntax = \"proto3\";\nmessage M {\n  int32 x = 0;\n}\n")
    match loam::parse_schema("bad.proto", &bad) {
        Ok(s2) => { return 1 }
        Err(e) => {
            var msg: bytes = seq_new()
            loam::append_error(&mut msg, &e)
            push(msg, '\n')
            let w = fs::write_all(1, &msg)
            // bad.proto:3:9: BadSchema: field number out of range
        }
    }
    return 0
}
```

Messages, fields, enums and oneofs are `i32` ids into the schema's
sequences: `find_message_str`, `find_field_str` and `field_by_number` look
them up, and `s.fields[f]` (a `FieldDesc`) holds a field's name, number,
kind, label, JSON name, presence, packing and default.

### Dynamic messages

`decode` reads bytes into a `Message` for a message id. Accessors take the
schema, the message, a node (0 is the root; sub-messages are other nodes)
and a field id. With this `person.proto` beside the program:

```proto
syntax = "proto3";
package demo;
import "google/protobuf/timestamp.proto";

message Person {
  string name = 1;
  int32 id = 2;
  repeated string phones = 4;
  map<string, int64> scores = 8;
  google.protobuf.Timestamp born = 19;
}
```

```cave
use std::Result

fn main() -> i32 {
    // Read the .proto file; its imports of the well-known types are built in.
    match fs::read_all("person.proto") {
        Ok(proto) => { return run(&proto) }
        Err(e) => { return 1 }
    }
}

fn run(proto: &bytes) -> i32 {
    match loam::parse_schema("person.proto", proto) {
        Ok(s) => {
            let person = loam::find_message_str(&s, "demo.Person")
            // name "Ada", id 7, phones ["1"], scores {"go": 3}, born 100 s.
            var input: bytes = seq_new()
            loam::append_string_field(&mut input, 1, "Ada")
            loam::append_varint_field(&mut input, 2, 7)
            loam::append_string_field(&mut input, 4, "1")
            let e = loam::begin_len(&mut input, 8)
            loam::append_string_field(&mut input, 1, "go")
            loam::append_varint_field(&mut input, 2, 3)
            loam::end_len(&mut input, e)
            let b = loam::begin_len(&mut input, 19)
            loam::append_varint_field(&mut input, 1, 100)
            loam::end_len(&mut input, b)

            match loam::decode(&s, person, &input) {
                Ok(m) => {
                    let id = loam::find_field_str(&s, person, "id")
                    print(loam::get_int(&s, &m, 0, id))           // 7

                    let text = loam::to_text_line(&s, &m)
                    let w1 = fs::write_all(1, &text)
                    print("")
                    // name: "Ada" id: 7 phones: "1" scores { key: "go" value: 3 } born { seconds: 100 }

                    match loam::to_json(&s, &m, &loam::json_options()) {
                        Ok(j) => {
                            let w2 = fs::write_all(1, &j)
                            print("")
                            // {"name":"Ada","id":7,"phones":["1"],"scores":{"go":"3"},"born":"1970-01-01T00:01:40Z"}
                        }
                        Err(err) => { return 1 }
                    }
                    let out = loam::encode(&s, &m)
                    print(std::bytes_eq(&out, &input))            // true
                }
                Err(err) => { return 1 }
            }
        }
        Err(err) => {
            var msg: bytes = seq_new()
            loam::append_error(&mut msg, &err)              // file:line:col: Kind: detail
            let w = fs::write_all(2, &msg)
            return 1
        }
    }
    return 0
}
```

To build a message, start from `message_new` and use `set_*`, `add_*`,
`mutable_message` and `add_message` (which also adds a map entry, whose key
and value are then set). Setting a member of a oneof clears the others.
With `order.proto`:

```proto
syntax = "proto3";

message Order {
  message Line { string sku = 1; uint32 qty = 2; }
  string id = 1;
  repeated Line lines = 2;
  map<string, string> tags = 3;
  oneof pay { string card = 4; bool cash = 5; }
}
```

```cave
use std::Result

fn main() -> i32 {
    // Read the .proto file; its imports of the well-known types are built in.
    match fs::read_all("order.proto") {
        Ok(proto) => { return run(&proto) }
        Err(e) => { return 1 }
    }
}

fn run(proto: &bytes) -> i32 {
    match loam::parse_schema("order.proto", proto) {
        Ok(s) => {
            let order = loam::find_message_str(&s, "Order")
            let line = loam::find_message_str(&s, "Order.Line")
            let f_id = loam::find_field_str(&s, order, "id")
            let f_lines = loam::find_field_str(&s, order, "lines")
            let f_tags = loam::find_field_str(&s, order, "tags")
            let f_card = loam::find_field_str(&s, order, "card")
            let f_cash = loam::find_field_str(&s, order, "cash")
            let f_sku = loam::find_field_str(&s, line, "sku")
            let f_qty = loam::find_field_str(&s, line, "qty")

            var m = loam::message_new(&s, order)
            let a = loam::set_string(&s, &mut m, 0, f_id, "A-1")
            let l = loam::add_message(&s, &mut m, 0, f_lines)    // node of the new Line
            let b = loam::set_string(&s, &mut m, l, f_sku, "nut")
            let c = loam::set_int(&s, &mut m, l, f_qty, 12)
            let t = loam::add_message(&s, &mut m, 0, f_tags)     // a map entry
            let d = loam::set_string(&s, &mut m, t, loam::map_key_field(&s, f_tags), "gift")
            let e = loam::set_string(&s, &mut m, t, loam::map_value_field(&s, f_tags), "yes")
            let g = loam::set_string(&s, &mut m, 0, f_card, "visa")
            let h = loam::set_bool(&s, &mut m, 0, f_cash, true)  // clears `card`

            let text = loam::to_text(&s, &m)
            let w = fs::write_all(1, &text)
            // id: "A-1"
            // lines {
            //   sku: "nut"
            //   qty: 12
            // }
            // tags {
            //   key: "gift"
            //   value: "yes"
            // }
            // cash: true

            // Back from JSON, and compared.
            let json = std::bytes_from_str("{\"id\":\"A-1\",\"lines\":[{\"sku\":\"nut\",\"qty\":12}],\"tags\":{\"gift\":\"yes\"},\"cash\":true}")
            match loam::from_json(&s, order, &json, &loam::json_options()) {
                Ok(m2) => { print(loam::messages_equal(&s, &m, &m2)) }   // true
                Err(err) => {
                    var msg: bytes = seq_new()
                    loam::append_error(&mut msg, &err)    // line:col: Kind: detail
                    let w2 = fs::write_all(2, &msg)
                    return 1
                }
            }
        }
        Err(err) => { return 1 }
    }
    return 0
}
```

`merge` and `merge_message` merge with protobuf's rules (scalars replaced,
repeated fields appended, messages merged recursively). `encode` writes the
deterministic encoding: fields in number order, map entries sorted by key,
unknown fields last.

### JSON

`to_json` and `from_json` follow the
[proto3 JSON mapping](https://protobuf.dev/programming-guides/json/), with
the output of the C++ library's `MessageToJsonString`: lowerCamelCase
names (or the `.proto` names with `proto_names`), 64-bit integers as
strings, bytes as base64, enums by name, `NaN` and `Infinity` as strings,
and the special forms of `Timestamp`, `Duration`, `FieldMask`, `Struct`,
`Value`, `ListValue`, `Empty`, the wrappers, and `Any` when its type is in
the schema. `JsonOptions` also offers `emit_defaults`, `enums_as_ints`,
`pretty` (the C++ `add_whitespace` layout) and, for parsing,
`ignore_unknown`. Parse errors carry the line and column.

The text format (`to_text`, `to_text_line`, `from_text`) is the one
`protoc --decode` writes and `protoc --encode` reads.

### Generated code

`examples/protoc-cave` writes a Cave module for a `.proto` file:

```sh
quarry build --compiler /path/to/cave --manifest examples/protoc-cave/quarry.manifest
examples/protoc-cave/quarry-out person.proto > my-app/src/person_pb.cave
```

Each message becomes a struct of plain fields with `<Name>_new`,
`<Name>_encode`, `<Name>_decode` and `<Name>_merge`; nested names are joined
with `_` and the package is dropped. A singular message field is a sequence
of zero or one element; a field with explicit presence has a `has_<name>`
flag; a oneof has a `<oneof>_case` field holding the number of the member
that is set (0 for none); a map is a sequence of entry structs. Each enum
value becomes a function returning its number, with `<Enum>_known` and
`<Enum>_name`. The generated module depends on loam's wire layer, not on the
schema, and sits beside the code that uses it:

```cave
use std::Result

// person_pb.cave, written by examples/protoc-cave, sits beside this file.
fn main() -> i32 {
    var p = person_pb::Person_new()
    p.name = std::bytes_from_str("Ada")
    p.id = 7
    push(p.phones, std::bytes_from_str("555-0100"))
    var born = person_pb::google_protobuf_Timestamp_new()
    born.seconds = 100
    push(p.born, born)                       // a singular message: zero or one element

    var out: bytes = seq_new()
    person_pb::Person_encode(&p, &mut out)
    print(len(out))                          // 22

    match person_pb::Person_decode(&out) {
        Ok(q) => {
            print(q.id)                          // 7
            print(len(q.phones))                 // 1
        }
        Err(e) => {
            var msg: bytes = seq_new()
            loam::append_error(&mut msg, &e)
            let w = fs::write_all(2, &msg)
            return 1
        }
    }
    return 0
}
```

Generated code reads and writes exactly what the dynamic layer does (the
tests and the cross-check compare them); for JSON or text, decode its
output with the dynamic layer.

## API

Types:

- `ErrorKind`: `Truncated`, `VarintTooLong`, `BadWireType`,
  `BadFieldNumber`, `GroupMismatch`, `TooDeep`, `BadUtf8`, `LengthTooLarge`
  (wire); `Syntax`, `Duplicate`, `Undefined`, `BadSchema`, `MissingImport`
  (schemas); `BadJson`, `BadText`, `UnknownField`, `BadValue`,
  `OutOfRange`, `WrongType` (values).
- `Error`: `kind`, `offset` (byte offset, -1 if none), `line` and `col`
  (1-based, 0 if none), `file` (schema errors), `detail`.
- `Field` (from `next_field`): `number`, `wire_type`, `value` (a varint's
  64 bits, or the fixed32 or fixed64 bits), `start` and `end` (the payload
  of a length-delimited field or the content of a group), `tag_start` and
  `next` (the whole field is `input[tag_start:next]`).
- `Reader`: `pos`, `end`, `end_group`, `depth_limit`.
- `Schema`, holding `files` (`FileDesc`), `messages` (`MessageDesc`),
  `fields` (`FieldDesc`), `enums` (`EnumDesc`), `values` (`EnumValueDesc`)
  and `oneofs` (`OneofDesc`), all indexed by id; `Features` (edition
  features). Their fields are documented in `src/loam.cave` and in
  `loam.api.json`.
- `Message`: a message tree, read and changed through the accessors.
- `JsonOptions`: `proto_names`, `emit_defaults`, `enums_as_ints`, `pretty`,
  `ignore_unknown`.

### Errors

| Function | What it does |
|---|---|
| `error_kind_name(kind: ErrorKind) -> str` | The name of an error kind, such as `Truncated`. |
| `append_error(out: &mut bytes, e: &Error)` | Append a one-line description: `file:line:col: Kind: detail` for text input, `Kind at offset N: detail` for binary input. |

### Integer helpers

| Function | What it does |
|---|---|
| `as_int32(v: i64) -> i64` | The low 32 bits of `v` sign-extended: how an int32, sint32 (after `unzigzag32`), sfixed32 or enum value read from the wire is held. |
| `as_uint32(v: i64) -> i64` | The low 32 bits of `v` as 0 .. 2^32 - 1: how a uint32 or fixed32 value read from the wire is held. |
| `wire_error(kind: ErrorKind, offset: i32, detail: &str) -> Error` | An error of kind `kind` at byte `offset`, for code built on the wire layer (such as generated code). |
| `zigzag32(v: i64) -> i64` | ZigZag-encode a 32-bit value (sint32): 0, -1, 1, -2 ... become 0, 1, 2, 3 ...; the result is 0 .. 2^32 - 1. |
| `zigzag64(v: i64) -> i64` | ZigZag-encode a 64-bit value (sint64); the result is a 64-bit pattern. |
| `unzigzag32(bits: i64) -> i64` | Decode a ZigZag value read from the wire as a 32-bit field (sint32); only the low 32 bits of `bits` count. |
| `unzigzag64(bits: i64) -> i64` | Decode a ZigZag value (sint64). |
| `append_u64_decimal(out: &mut bytes, bits: i64)` | Append the unsigned decimal form of a 64-bit pattern (uint64 and fixed64 values). |

### Float bit patterns

| Function | What it does |
|---|---|
| `f64_from_bits(bits: i64) -> f64` | The `f64` with the IEEE 754 binary64 bit pattern `bits`. Exact; every NaN pattern gives NaN. |
| `f64_to_bits(x: f64) -> i64` | The IEEE 754 binary64 bit pattern of `x`. Exact, -0.0 included; NaN gives 0x7ff8000000000000. |
| `f32_to_bits(x: f64) -> i64` | The IEEE 754 binary32 bit pattern (0 .. 2^32 - 1) of `x` rounded to single precision, to nearest; NaN gives 0x7fc00000. |
| `f32_from_bits(bits: i64) -> f64` | The value of the binary32 bit pattern held in the low 32 bits of `bits`, as an exact `f64`. |
| `round_to_f32(x: f64) -> f64` | `x` rounded to the nearest binary32 value (overflow gives an infinity), as an `f64`. |

### Wire format: writing

| Function | What it does |
|---|---|
| `wire_varint() -> i32` | Wire type 0: varint. |
| `wire_i64() -> i32` | Wire type 1: 64-bit (fixed64, sfixed64, double). |
| `wire_len() -> i32` | Wire type 2: length-delimited (string, bytes, messages, packed repeated). |
| `wire_sgroup() -> i32` | Wire type 3: start group. |
| `wire_egroup() -> i32` | Wire type 4: end group. |
| `wire_i32() -> i32` | Wire type 5: 32-bit (fixed32, sfixed32, float). |
| `max_field_number() -> i32` | The largest field number, 2^29 - 1. |
| `append_varint(out: &mut bytes, v: i64)` | Append a varint holding the 64 bits of `v` (a negative value takes 10 bytes). |
| `varint_size(v: i64) -> i32` | The number of bytes `append_varint` writes for `v`: 1 to 10. |
| `append_tag(out: &mut bytes, field: i32, wire_type: i32) -> bool` | Append a field tag: `(field << 3) \| wire_type`. False, appending nothing, if `field` is not 1 .. 2^29 - 1 or `wire_type` not 0 .. 5. |
| `append_fixed32(out: &mut bytes, v: i64)` | Append the low 32 bits of `v` as 4 little-endian bytes (fixed32, sfixed32). |
| `append_fixed64(out: &mut bytes, v: i64)` | Append the 64 bits of `v` as 8 little-endian bytes (fixed64, sfixed64). |
| `append_float_bits(out: &mut bytes, x: f64)` | Append `x` rounded to binary32, as 4 bytes (float). |
| `append_double_bits(out: &mut bytes, x: f64)` | Append `x` as 8 bytes (double). |
| `append_len_bytes(out: &mut bytes, data: &[u8])` | Append a length prefix and the bytes (the payload of a string, bytes or message field). |
| `append_varint_field(out: &mut bytes, field: i32, v: i64)` | Append a varint field: tag and value (int32, int64, uint32, uint64, bool, enum). For int32 and enum a negative value takes 10 bytes, as protobuf requires. |
| `append_sint32_field(out: &mut bytes, field: i32, v: i64)` | Append a sint32 field (ZigZag). |
| `append_sint64_field(out: &mut bytes, field: i32, v: i64)` | Append a sint64 field (ZigZag). |
| `append_fixed32_field(out: &mut bytes, field: i32, v: i64)` | Append a fixed32 or sfixed32 field. |
| `append_fixed64_field(out: &mut bytes, field: i32, v: i64)` | Append a fixed64 or sfixed64 field. |
| `append_float_field(out: &mut bytes, field: i32, x: f64)` | Append a float field (rounded to binary32). |
| `append_double_field(out: &mut bytes, field: i32, x: f64)` | Append a double field. |
| `append_bool_field(out: &mut bytes, field: i32, v: bool)` | Append a bool field. |
| `append_bytes_field(out: &mut bytes, field: i32, data: &[u8])` | Append a length-delimited field: tag, length and the bytes (string, bytes, or an encoded message). |
| `append_string_field(out: &mut bytes, field: i32, s: &str)` | Append a string field from text. |
| `begin_len(out: &mut bytes, field: i32) -> i32` | Start a length-delimited field whose length is not known yet: append its tag and one placeholder byte, and return a mark for `end_len`. Write the payload, then call `end_len`. Fields may nest. |
| `end_len(out: &mut bytes, mark: i32)` | Finish the field started by `begin_len`: write the payload's length in front of it, moving the payload when the length needs more than one byte. Moving costs time linear in the payload, so deep nesting written this way is quadratic in the depth. |
| `append_start_group(out: &mut bytes, field: i32) -> bool` | Append the start-group tag of a group field; write its fields, then `append_end_group`. |
| `append_end_group(out: &mut bytes, field: i32) -> bool` | Append the end-group tag of a group field. |

### Wire format: reading

| Function | What it does |
|---|---|
| `default_depth_limit() -> i32` | The default nesting limit: 100, as in the C++ library. |
| `reader(input: &[u8]) -> Reader` | A reader over all of `input`. |
| `reader_range(input: &[u8], start: i32, end: i32) -> Reader` | A reader over `input[start:end]`, such as a sub-message's payload or a group's content. Offsets stay those of `input`. |
| `reader_done(r: &Reader) -> bool` | Whether the reader has consumed its region. |
| `read_varint(input: &[u8], pos: i32) -> Result<i64, Error>` | Read one varint at `input[pos]`: its 64 bits, or `Truncated` / `VarintTooLong`. Ten bytes at most; bits past the 64th are ignored, as the C++ library does. |
| `next_field(r: &mut Reader, input: &[u8]) -> Result<Field, Error>` | Read the next field. At the end of the region returns a field with `number` 0. A tag is read as the C++ library reads it: five bytes at most, bits past the 32nd ignored. |
| `field_float(f: Field) -> f64` | The value of a fixed32 or float field as an `f64` (binary32 widened exactly). |
| `field_double(f: Field) -> f64` | The value of a fixed64 or double field as an `f64`. |
| `field_bytes(input: &[u8], f: Field) -> bytes` | Copy a length-delimited field's payload out of `input`. |
| `field_text_eq(input: &[u8], f: Field, s: &str) -> bool` | Whether the payload of field `f` equals the text `s`. |
| `sub_reader(r: &Reader, input: &[u8], f: Field) -> Reader` | A reader over the payload of a length-delimited field or the content of a group, for reading a sub-message, keeping the parent's depth limit minus one. |
| `enter(r: &Reader, input: &[u8], f: Field) -> Result<Reader, Error>` | A reader for the payload of message field `f` (wire type 2) or the content of group `f` (wire type 3), one level deeper than `r`. `TooDeep` when `r` is already at its nesting limit. |
| `field_string(input: &[u8], f: Field, check_utf8: bool) -> Result<bytes, Error>` | The payload of string or bytes field `f`, checked as UTF-8 when `check_utf8` (`BadUtf8` otherwise). |
| `read_packed(input: &[u8], f: Field, wire_type: i32, out: &mut [i64]) -> Result<i32, Error>` | Read every element of a packed repeated field's payload into `out`: wire type 0 (varints), 5 (4 bytes each) or 1 (8 bytes each). Values are as `Field.value` holds them. `Truncated` if the payload ends inside an element. |
| `append_unknown_field(out: &mut bytes, input: &[u8], f: Field)` | Append field `f` (read from `input` by `next_field`) to `out` in canonical form: a minimal tag and varints, groups rewritten field by field. |

### UTF-8

| Function | What it does |
|---|---|
| `utf8_valid(b: &[u8]) -> bool` | Whether `b` is well-formed UTF-8 (no overlong forms, surrogates, or values above U+10FFFF). |

### Exact decimal forms of floats (for printing as the C++ library does)

| Function | What it does |
|---|---|
| `append_double(out: &mut bytes, x: f64)` | Append `x` as the protobuf libraries print a double in the text format: `%.15g` if that reads back exactly, else `%.17g`; `inf`, `-inf`, `nan`. |
| `append_float(out: &mut bytes, x: f64)` | Append `x`, rounded to binary32, as the protobuf libraries print a float: `%.6g` if that reads back as the same float, else `%.9g` (always `%.9g` for a subnormal); `inf`, `-inf`, `nan`. |

### Schema: descriptors

| Function | What it does |
|---|---|
| `schema_new() -> Schema` | An empty schema. |

### Schema: parser

| Function | What it does |
|---|---|
| `kind_name(kind: i32) -> str` | The .proto name of a field kind (1 .. 18), such as `int32`; `group`, `message` and `enum` for 10, 11 and 14. |
| `add_file(s: &mut Schema, name: &[u8], text: &[u8]) -> Result<i32, Error>` | Parse one `.proto` file into the schema, under the name other files use to import it (such as `foo/bar.proto`). Returns the file id. Type names are resolved later, by `link`. Errors carry the line and column (1-based; columns count bytes). |

### Schema: built-in well-known types

| Function | What it does |
|---|---|
| `builtin_proto(name: &[u8], out: &mut bytes) -> bool` | The source of a built-in `google/protobuf/*.proto` file (any, duration, timestamp, empty, field_mask, struct, wrappers), appended to `out`. False for another name. `link` adds these files when an import names one that was not added. |
| `wkt_kind(full_name: &[u8]) -> i32` | The well-known type code of a message full name: 1 Any, 2 Duration, 3 Timestamp, 4 Empty, 5 FieldMask, 6 Struct, 7 Value, 8 ListValue, 9 DoubleValue, 10 FloatValue, 11 Int64Value, 12 UInt64Value, 13 Int32Value, 14 UInt32Value, 15 BoolValue, 16 StringValue, 17 BytesValue; 0 for any other name. |

### Schema: linking

| Function | What it does |
|---|---|
| `link(s: &mut Schema) -> Result<i32, Error>` | Resolve type names, add the built-in files named by imports, apply the syntax's and edition features' rules, and check the schema (field numbers unique and in range, reserved numbers and names, map keys, defaults, proto3 enum rules). |
| `parse_schema(name: &str, text: &[u8]) -> Result<Schema, Error>` | Parse and link a single `.proto` file (imports of the built-in well-known types are allowed). |

### Schema: lookups

| Function | What it does |
|---|---|
| `find_message(s: &Schema, full_name: &[u8]) -> i32` | The id of the message with this full name (such as `pkg.Outer.Inner`, without a leading dot), or -1. |
| `find_message_str(s: &Schema, full_name: &str) -> i32` | `find_message` for a `str` name. |
| `find_enum(s: &Schema, full_name: &str) -> i32` | The id of the enum with this full name, or -1. |
| `find_field(s: &Schema, msg: i32, name: &[u8]) -> i32` | The id of the field of message `msg` with this .proto name, or -1. |
| `find_field_str(s: &Schema, msg: i32, name: &str) -> i32` | `find_field` for a `str` name. |
| `find_field_json(s: &Schema, msg: i32, name: &[u8]) -> i32` | The id of the field of message `msg` whose JSON name (`json_name`), .proto name or descriptor default JSON name (`foo_bar` -> `FooBar` for `_foo_bar`) is `name`, or -1. The JSON name is tried first. |
| `field_by_number(s: &Schema, msg: i32, number: i32) -> i32` | The id of the field of message `msg` with this number, or -1. Binary search: O(log fields). Needs a linked schema. |
| `field_count(s: &Schema, msg: i32) -> i32` | The number of fields of message `msg` (0 for a bad id). |
| `field_at(s: &Schema, msg: i32, i: i32) -> i32` | The id of field `i` (declaration order) of message `msg`, or -1. |
| `is_map_field(s: &Schema, f: i32) -> bool` | Whether field `f` is a map field (`map<K, V>`). |
| `map_key_field(s: &Schema, f: i32) -> i32` | The key field (number 1) of map field `f`'s entry type, or -1. |
| `map_value_field(s: &Schema, f: i32) -> i32` | The value field (number 2) of map field `f`'s entry type, or -1. |
| `enum_value_name(s: &Schema, e: i32, number: i64, out: &mut bytes) -> bool` | Append the name of the first value of enum `e` with this number; false (appending nothing) if there is none. |
| `enum_value_number(s: &Schema, e: i32, name: &[u8]) -> Option<i64>` | The number of the value of enum `e` named `name`, if any. |

### Dynamic messages

| Function | What it does |
|---|---|
| `message_new(s: &Schema, msg: i32) -> Message` | An empty message of type `msg`: just the root node 0. |
| `node_type(m: &Message, node: i32) -> i32` | The message type id of node `node`, or -1 for a bad node. |
| `decode(s: &Schema, msg: i32, input: &[u8]) -> Result<Message, Error>` | Decode `input` as a message of type `msg` (a linked schema's message id). |
| `merge(s: &Schema, m: &mut Message, node: i32, input: &[u8]) -> Result<i32, Error>` | Merge `input` into node `node` of `m` with the rules of `decode`. On error the node may hold part of the input. |

### Dynamic messages: encoding

| Function | What it does |
|---|---|
| `append_encoded(s: &Schema, m: &Message, node: i32, out: &mut bytes)` | Append the encoding of node `node` (0 for the whole message): fields in field-number order, packed where the field is, map entries one per key (the last one set) in key order, unknown fields last in the order they were read. |
| `encode(s: &Schema, m: &Message) -> bytes` | The encoding of the whole message (see `append_encoded`). |
| `encoded_size(s: &Schema, m: &Message, node: i32) -> i32` | The size in bytes of node `node`'s encoding. |
| `messages_equal(s: &Schema, a: &Message, b: &Message) -> bool` | Whether two messages have the same encoding (so equal content, maps compared as maps, unknown fields compared as bytes). |
| `merge_message(s: &Schema, dst: &mut Message, dnode: i32, src: &Message, snode: i32) -> Result<i32, Error>` | Merge node `snode` of `src` into node `dnode` of `dst` (both of the same type) with protobuf's merge rules, as if `src` were encoded and decoded into `dst`. |

### Dynamic messages: accessors

| Function | What it does |
|---|---|
| `has_field(s: &Schema, m: &Message, node: i32, f: i32) -> bool` | Whether field `f` is set in node `node`. For a repeated field: whether it has an element. For a field without presence (proto3 implicit): whether it holds a value other than its default, as the C++ library reports. |
| `field_len(s: &Schema, m: &Message, node: i32, f: i32) -> i32` | The number of elements of repeated field `f` (map fields count every entry read, duplicates included); for a singular field 1 if it is set, else 0. |
| `which_oneof(s: &Schema, m: &Message, node: i32, oneof: i32) -> i32` | The id of the member of oneof `oneof` that is set in `node`, or -1. |
| `get_int(s: &Schema, m: &Message, node: i32, f: i32) -> i64` | The integer value of singular field `f` (integer kinds, enum, bool as 0 or 1), or its default when unset. 0 for a field of another kind or a bad id. |
| `get_float(s: &Schema, m: &Message, node: i32, f: i32) -> f64` | The value of singular float or double field `f`, or its default. |
| `get_bool(s: &Schema, m: &Message, node: i32, f: i32) -> bool` | The value of singular bool field `f`, or its default. |
| `get_bytes(s: &Schema, m: &Message, node: i32, f: i32, out: &mut bytes) -> bool` | Append the value of singular string or bytes field `f` (or its default) to `out`. False for a field of another kind. |
| `get_message(s: &Schema, m: &Message, node: i32, f: i32) -> i32` | The node of singular message field `f`, or -1 when unset. |
| `get_int_at(s: &Schema, m: &Message, node: i32, f: i32, i: i32) -> i64` | Element `i` of repeated integer, enum or bool field `f` (0 if out of range). |
| `get_float_at(s: &Schema, m: &Message, node: i32, f: i32, i: i32) -> f64` | Element `i` of repeated float or double field `f` (0.0 if out of range). |
| `get_bytes_at(s: &Schema, m: &Message, node: i32, f: i32, i: i32, out: &mut bytes) -> bool` | Append element `i` of repeated string or bytes field `f`; false if out of range. |
| `get_message_at(s: &Schema, m: &Message, node: i32, f: i32, i: i32) -> i32` | The node of element `i` of repeated message field `f` (map fields: an entry message with fields `key` and `value`), or -1. |
| `map_find_int(s: &Schema, m: &Message, node: i32, f: i32, key: i64) -> i32` | The entry node of map field `f` whose integer or bool key is `key` (the last one, as decoding keeps it), or -1. |
| `map_find_bytes(s: &Schema, m: &Message, node: i32, f: i32, key: &[u8]) -> i32` | The entry node of string-keyed map field `f` whose key is `key` (the last one), or -1. |
| `set_int(s: &Schema, m: &mut Message, node: i32, f: i32, v: i64) -> bool` | Set singular integer, enum or bool field `f`; the value is reduced to the field's range (int32: low 32 bits, sign-extended; uint32: low 32 bits; bool: nonzero is 1). Clears the other members of its oneof. |
| `set_float(s: &Schema, m: &mut Message, node: i32, f: i32, x: f64) -> bool` | Set singular float or double field `f` (a float is rounded to binary32). |
| `set_bool(s: &Schema, m: &mut Message, node: i32, f: i32, v: bool) -> bool` | Set singular bool field `f`. |
| `set_bytes(s: &Schema, m: &mut Message, node: i32, f: i32, data: &[u8]) -> bool` | Set singular string or bytes field `f` to a copy of `data`. A string field is not checked for UTF-8 here; `to_json` reports invalid text. |
| `set_string(s: &Schema, m: &mut Message, node: i32, f: i32, text: &str) -> bool` | Set singular string field `f` from text. |
| `mutable_message(s: &Schema, m: &mut Message, node: i32, f: i32) -> i32` | The node of singular message field `f`, made (empty) if it is not set; -1 for a field of another kind. |
| `add_int(s: &Schema, m: &mut Message, node: i32, f: i32, v: i64) -> bool` | Append to repeated integer, enum or bool field `f`. |
| `add_float(s: &Schema, m: &mut Message, node: i32, f: i32, x: f64) -> bool` | Append to repeated float or double field `f`. |
| `add_bytes(s: &Schema, m: &mut Message, node: i32, f: i32, data: &[u8]) -> bool` | Append a copy of `data` to repeated string or bytes field `f`. |
| `add_string(s: &Schema, m: &mut Message, node: i32, f: i32, text: &str) -> bool` | Append text to repeated string field `f`. |
| `add_message(s: &Schema, m: &mut Message, node: i32, f: i32) -> i32` | Append an empty message to repeated message field `f` (for a map field: a new entry, whose `key` and `value` fields are then set) and return its node, or -1. |
| `clear_field(s: &Schema, m: &mut Message, node: i32, f: i32) -> bool` | Clear field `f` of `node`: a singular field becomes unset, a repeated one empty. Storage is not reclaimed. |
| `unknown_fields(m: &Message, node: i32, out: &mut bytes)` | Append the unknown fields of `node` (tags included, in canonical form) to `out`. |
| `discard_unknown(m: &mut Message)` | Drop the unknown fields of every node. |
| `is_initialized(s: &Schema, m: &Message) -> bool` | Whether every `required` field (proto2) is set, in the whole tree. `decode` does not check this; the C++ library's `ParseFromString` does. |

### Text format: output

| Function | What it does |
|---|---|
| `append_text(s: &Schema, m: &Message, node: i32, out: &mut bytes)` | Append node `node` in the protobuf text format, as the C++ library's `TextFormat::PrintToString` writes it: one field per line, two spaces of indent per level, fields in number order, map entries sorted by key, strings and bytes C-escaped (octal for bytes outside printable ASCII), enums by name, unknown fields by number last. |
| `to_text(s: &Schema, m: &Message) -> bytes` | The whole message in the text format (see `append_text`). |
| `to_text_line(s: &Schema, m: &Message) -> bytes` | The whole message in the text format on one line, as the C++ library's `ShortDebugString` writes it: `a: 1 b { c: 2 }`. |

### Text format: parsing

| Function | What it does |
|---|---|
| `from_text(s: &Schema, msg: i32, text: &[u8]) -> Result<Message, Error>` | Parse the text format into a new message of type `msg`. |

### JSON: options, base64, time

| Function | What it does |
|---|---|
| `json_options() -> JsonOptions` | The default options: all false (compact output, JSON names, defaults left out). |
| `append_base64(out: &mut bytes, data: &[u8])` | Append the standard base64 encoding of `data`, with `=` padding. |
| `decode_base64(text: &[u8], out: &mut bytes) -> bool` | Decode base64 (standard or URL-safe alphabet; padding optional) and append the bytes. False for invalid input (bad characters, a lone trailing character, misplaced padding). Bits left over after the last whole byte are ignored, as libprotobuf ignores them. |
| `timestamp_min_seconds() -> i64` | The smallest Timestamp seconds JSON can write: 0001-01-01T00:00:00Z. |
| `timestamp_max_seconds() -> i64` | The largest Timestamp seconds JSON can write: 9999-12-31T23:59:59Z. |
| `append_timestamp(out: &mut bytes, seconds: i64, nanos: i64) -> bool` | Append a Timestamp as RFC 3339 text in UTC (`1972-01-01T10:00:20.021Z`), with 0, 3, 6 or 9 fraction digits. False (appending nothing) when out of the JSON range or `nanos` is not 0 .. 999999999. |
| `duration_max_seconds() -> i64` | The largest Duration magnitude in seconds JSON accepts: 315576000000 (10000 years). |
| `append_duration(out: &mut bytes, seconds: i64, nanos: i64) -> bool` | Append a Duration as JSON writes it (`-1.500s`). False when out of range or when the signs of `seconds` and `nanos` differ. |
| `parse_timestamp(t: &[u8], seconds: &mut i64, nanos: &mut i64) -> bool` | Parse RFC 3339 text (`2020-01-01T00:00:00.5Z`, or an offset such as `+01:00`; upper-case `T` and `Z`, 0 to 9 fraction digits) into seconds and nanoseconds since the epoch, through `seconds` and `nanos`. |
| `parse_duration(t: &[u8], seconds: &mut i64, nanos: &mut i64) -> bool` | Parse Duration text (`-1.5s`, `3s`, `0.000000001s`) into seconds and nanoseconds (both negative for a negative duration). False if invalid or out of range. |

### JSON: output

| Function | What it does |
|---|---|
| `append_json(s: &Schema, m: &Message, node: i32, opts: &JsonOptions, out: &mut bytes) -> Result<i32, Error>` | Append node `node` (0 for the whole message) as proto3 canonical JSON: fields in number order under their JSON names (or .proto names), 64-bit integers as strings, bytes as base64, enums by name, floats as the C++ library prints them (`NaN`, `Infinity` as strings), map keys as strings, well-known types in their special forms (Timestamp, Duration, FieldMask, Struct, Value, ListValue, the wrappers, Empty, and Any when its type is in the schema). |
| `to_json(s: &Schema, m: &Message, opts: &JsonOptions) -> Result<bytes, Error>` | The whole message as JSON (see `append_json`). |

### JSON: parsing

| Function | What it does |
|---|---|
| `from_json(s: &Schema, msg: i32, text: &[u8], opts: &JsonOptions) -> Result<Message, Error>` | Parse proto3 JSON into a new message of type `msg`. |

### Code generation: Cave source for the types of a .proto file

| Function | What it does |
|---|---|
| `generate_cave(s: &Schema, file: i32, out: &mut bytes) -> Result<i32, Error>` | Append Cave source for the messages and enums of file `file`, and every type they use from other files, to `out`. |

## Examples

`examples/protodump` prints a binary message in the text format, as `protoc
--decode` does, or without a schema as `protoc --decode_raw` does:

```sh
quarry build --compiler /path/to/cave --manifest examples/protodump/quarry.manifest
protoc --encode=demo.Person -I examples/protoc-cave examples/protoc-cave/sample.proto < person.txt > person.bin
examples/protodump/quarry-out examples/protoc-cave/sample.proto demo.Person < person.bin
# name: "Ada"
# id: 7
# phones: "555-0100"
# home {
#   street: "Main"
#   zip: 9
# }
# ...
examples/protodump/quarry-out --raw < person.bin
# 1: "Ada"
# 2: 7
# ...
printf '\x12\x09abc' | examples/protodump/quarry-out examples/protoc-cave/sample.proto demo.Person
# protodump: Truncated at offset 1: length past the end   (exit status 1)
```

Further arguments name imported `.proto` files. On a message encoded by
`protoc --encode` from `sample.proto`, both modes printed exactly what
`protoc --decode` and `protoc --decode_raw` print.

`examples/protoc-cave` is the code generator described above.
`tests/sample_pb.cave` is its output for `examples/protoc-cave/sample.proto`.

## Differences from libprotobuf

Where the two disagree on valid input, it is listed here; the cross-check
found no other differences.

Loam is stricter in these cases, where libprotobuf 31.1 accepts:

- JSON: a field given twice in one object (libprotobuf keeps the last);
  trailing commas; `null` as a list element or map value; raw control
  characters (U+0000 to U+001F) inside strings, which RFC 8259 forbids;
  numbers in strings with spaces, `+`, hex, `1.`, `.5`, or `inf`/`nan` in
  any case (loam takes JSON number syntax and `NaN`, `Infinity`,
  `-Infinity`); a map key with spaces (`" 1"`).
- JSON Timestamps that name an impossible date or time (February 30,
  hour 24, second 60, an offset of 24 hours): libprotobuf normalizes them.
- The text format: invalid UTF-8 in a `string` field of a proto3 file (or
  with `utf8_validation = VERIFY`); libprotobuf logs it and accepts it.

And these differ in output:

- A `Timestamp` with nanos outside 0 .. 999999999 is a `BadValue` error in
  `to_json`; libprotobuf writes a malformed string.
- A `FieldMask` path containing characters that JSON must escape is
  escaped; libprotobuf writes it raw.
- A map field given the same key twice keeps the last entry, as the map
  semantics say. libprotobuf's `DynamicMessage` keeps both (its generated
  classes keep one).
- For a field named with a leading underscore (`_leading`), `from_json`
  accepts the JSON name `to_json` writes (`Leading`), which libprotobuf
  cannot parse back.

## Limits and behaviour worth knowing

- Supported: proto2 (groups, required, defaults, closed enums,
  `extensions` ranges), proto3 (implicit presence, `optional`, open enums,
  packed by default), and edition 2023 with the features `field_presence`,
  `enum_type`, `repeated_field_encoding`, `utf8_validation`,
  `message_encoding` and `json_format`, set on files, messages, fields,
  oneofs and enums and inherited as the spec says. Other editions (such as
  2024) are rejected, as are unknown features.
- Not supported: extensions (`extend` blocks are parsed and skipped;
  extension fields are decoded as unknown fields), services (parsed and
  skipped), custom options (accepted and ignored), and the expanded `Any`
  form `[type.googleapis.com/...] { ... }` in the text format. The
  `json_name` option is honoured.
- Input must be complete in memory. Offsets are `i32`, so a buffer holds at
  most 2147483647 bytes.
- Nesting is limited to 100 levels of messages and groups, as in
  libprotobuf (`default_depth_limit`). JSON documents are limited the same
  way. Encoding, printing and comparing recurse once per level.
- `decode` does not check `required` fields (`is_initialized` does), and
  `set_bytes` does not check UTF-8 (`to_json` reports invalid text).
- Unknown fields are kept per message in canonical form (minimal tags and
  varints), as libprotobuf writes them back, and encoded after the known
  fields.
- `end_len` moves the payload when its length needs more than one byte, so
  deeply nested messages written with `begin_len` cost time quadratic in
  the depth. Messages built as a tree and encoded with `encode` are written
  in linear time.
- Generated code: a NaN with a payload is written back as the canonical
  quiet NaN (a Cave `f64` cannot carry a payload; the dynamic layer keeps
  the bits); a map given the same key twice keeps both entries in the
  sequence; there is no JSON or text output; two messages whose joined
  names collide (`A_B` and `A.B`) give a module that does not compile.

## Tests and cross-checks

```sh
cave test tests/loam_test.cave --dep loam=src
```

344 tests. They include the examples of the protobuf encoding guide,
the JSON mapping table's forms of every well-known type, the RFC 4648 base64
vectors, and byte sequences, text and JSON produced by `protoc` and
libprotobuf 31.1 for everything the guides leave open (float printing,
escapes, map order, merge rules, closed enums, groups, unknown fields).
`tests/sample_pb.cave` is compared with the generator's current output, and
round-trips a message against `protoc`'s encoding and the dynamic layer.

The cross-check programs are in `_crosscheck/loam` beside this package. A
C++ program linked with libprotobuf 31.1 generated random messages for three
schemas covering every field kind, maps of every key type, oneofs, the
well-known types, groups, closed enums, defaults and edition 2023 features,
and loam's output was compared with libprotobuf's:

| Check | sink3 (proto3) | sink2 (proto2) | ed (edition 2023) |
|---|---|---|---|
| Random messages | 3000 | 2000 | 2000 |
| Binary re-encoding identical | 2856 | 1989 | 1999 |
| Text format identical | 2856 | 1989 | 1999 |
| JSON identical (default, with names and defaults, pretty) | 2168 each | 1989 each | 1999 each |
| JSON error where libprotobuf errs too | 520 | - | - |
| Loam parses libprotobuf's JSON / text to the same message | 2336 / 2856 | 1989 / 1989 | 1999 / 1999 |
| libprotobuf parses loam's JSON / text to the same message | 2168 / 2856 | 1989 / 1989 | 1999 / 1999 |
| Differences | 0 | 0 | 0 |

Messages libprotobuf decoded with a duplicate map key (144, 11 and 1) were
left out, as were the JSON forms of 504 messages holding a Timestamp with
nanos out of range (see above). Every random message decoded the same way
in both (3000, 2000 and 2000 agreements).

A mutation fuzzer then fed both implementations about 6000 corrupted
binary, JSON and text inputs per schema (17676 in all). Loam never trapped.
Both rejected or both accepted with identical output in every case except
the ones listed under "Differences from libprotobuf": 120 inputs of
invalid UTF-8 in the text format, 4 raw control characters and 3 repeated
keys in JSON, and 8 inputs with a duplicate map key.

Generated code was checked the same way: for 2000 random messages per
schema, the generated decoder and encoder reproduced libprotobuf's encoding
of every message (5879 messages without duplicate map keys), and on 47919
mutated inputs the generated and dynamic decoders accepted and rejected the
same inputs. The 65 inputs whose re-encodings differed all differed only in
the payload of a NaN.

## License

MIT or Apache-2.0, at your option.
