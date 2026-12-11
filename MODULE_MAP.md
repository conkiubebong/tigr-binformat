# Module map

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
