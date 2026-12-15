# Changelog

## 0.1.0

First version.

- Wire format without a schema: `append_varint`, `append_tag`, fixed32 and
  fixed64, float and double, ZigZag, `append_*_field` writers for every
  scalar kind, `begin_len` / `end_len` for length-delimited fields whose
  length is filled in afterwards, and group tags. A `Reader` and
  `next_field` walk a buffer field by field with typed errors (truncation,
  over-long varints, bad wire types and field numbers, mismatched groups,
  nesting past 100 levels), reading tags as libprotobuf does;
  `read_packed`, `field_string`, `enter` and `append_unknown_field` help
  code built on top.
- Exact float handling without a bit-cast: `f64_to_bits`, `f64_from_bits`,
  `f32_to_bits`, `f32_from_bits`, `round_to_f32`, and `append_double` /
  `append_float`, which print floats digit for digit as libprotobuf does.
- A `.proto` parser for proto2, proto3 and edition 2023 (`add_file`,
  `link`, `parse_schema`) building a descriptor arena: nested types, enums
  (open and closed, aliases), oneofs, proto3 `optional`, maps, groups,
  defaults, reserved ranges and names, `extensions` ranges, `json_name`,
  `import public`, edition features with inheritance, and the well-known
  types built in. Errors carry the file, line and column.
- Dynamic messages: `decode`, `merge`, `encode` (deterministic, as
  libprotobuf's), `merge_message`, `messages_equal`, typed getters and
  setters, oneofs, maps, defaults, closed-enum and unknown-field
  preservation, `is_initialized`.
- The text format: `to_text`, `to_text_line` and `from_text`, as `protoc
  --decode` writes and `protoc --encode` reads.
- The proto3 JSON mapping both ways (`to_json`, `from_json`) with every
  well-known type, `JsonOptions` matching libprotobuf's options, and the
  Timestamp, Duration and base64 helpers.
- `generate_cave`: Cave structs with `_new`, `_encode`, `_decode` and
  `_merge` functions for the messages of a file, and functions for enum
  values.
- Examples: `protodump` (decode a binary message with a schema, or raw)
  and `protoc-cave` (the code generator).
