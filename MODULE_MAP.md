# Module map

## Capabilities

Install `tigr-binformat` with `daomai install tigr-binformat` and import `tigr_binformat`. Uses `hexcodec` and `strbytes` from `tigr-bytesutil` v0.1.5. The release declares Windows x64 and Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Encode and read protobuf base-128 varints and plain `int32` values | `encode_varint`, `encode_varint_i32_wire`, `varint_len_at`, `varint_value_at` | `tigr_binformat.tg` |
| Construct field tags and encode varint or UTF-8 string fields | `make_tag`, `encode_tag`, `encode_varint_field`, `encode_string_field` | `tigr_binformat.tg` |
| Read or write the bundled `Person` message | `Person`, `person_serialize_to_string`, `person_wire_is_well_formed`, `person_parse_from_string` | `tigr_binformat.tg` |

Wire bytes are represented as lowercase hexadecimal strings. Decoding expects a complete framed input. The checker covers the supported wire types and field lengths for the bundled message.

See the [consumer example](README.md#import).

Generated from the current .tg source tree for **tigr-binformat**.

- Distribution/import identifiers: `tigr_binformat`

## Source ownership

- `tigr_binformat.tg`

## Public API

- `tigr_binformat.tg` — `encode_string_field(field_number: int, value: str)`
- `tigr_binformat.tg` — `encode_tag(field_number: int, wire_type: int)`
- `tigr_binformat.tg` — `encode_varint_field(field_number: int, value: int)`
- `tigr_binformat.tg` — `encode_varint_i32_wire(value: int)`
- `tigr_binformat.tg` — `encode_varint(value: int)`
- `tigr_binformat.tg` — `make_tag(field_number: int, wire_type: int)`
- `tigr_binformat.tg` — `person_parse_from_string(hex_str: str)`
- `tigr_binformat.tg` — `person_serialize_to_string(p: Person)`
- `tigr_binformat.tg` — `person_wire_is_well_formed(hex_str: str)`
- `tigr_binformat.tg` — `varint_len_at(hex_str: str, pos: int)`
- `tigr_binformat.tg` — `varint_value_at(hex_str: str, pos: int)`

## Dependencies

- `tigr_binformat.tg` → `hexcodec`
- `tigr_binformat.tg` → `strbytes`
