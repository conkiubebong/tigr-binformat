# tigr-binformat

Encode protobuf wire primitives and the bundled `Person` message as lowercase hexadecimal strings.

## Capabilities

Install `tigr-binformat` with `daomai install tigr-binformat` and import `tigr_binformat`. Uses `hexcodec` and `strbytes` from `tigr-bytesutil` v0.1.5. The release declares Windows x64 and Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Encode and read protobuf base-128 varints and plain `int32` values | `encode_varint`, `encode_varint_i32_wire`, `varint_len_at`, `varint_value_at` | `tigr_binformat.tg` |
| Construct field tags and encode varint or UTF-8 string fields | `make_tag`, `encode_tag`, `encode_varint_field`, `encode_string_field` | `tigr_binformat.tg` |
| Read or write the bundled `Person` message | `Person`, `person_serialize_to_string`, `person_wire_is_well_formed`, `person_parse_from_string` | `tigr_binformat.tg` |

Wire bytes are represented as lowercase hexadecimal strings. Decoding expects a complete framed input. The checker covers the supported wire types and field lengths for the bundled message.

## Install

Run from the consumer project's directory.

```sh
daomai install tigr-bytesutil-0.1.5
daomai install tigr-binformat
```

You can also pass the ZIP URL from the [latest release](https://github.com/conkiubebong/tigr-binformat/releases/latest) to `daomai install`.

## Import

Save as `app.tg` and run `daomai run app.tg` after installation.

```tigr
from tigr_binformat import Person, person_parse_from_string, person_serialize_to_string

message = Person("Ada", 1, "")
encoded = person_serialize_to_string(message)
decoded = person_parse_from_string(encoded)
assert decoded.name == "Ada" and decoded.id == 1
print(encoded)
```

The example prints `0a034164611001`. The distribution exposes `tigr_binformat.tg` as `tigr_binformat`. It uses `hexcodec` and `strbytes` from `tigr-bytesutil`.

## Test

From this repository, check out any dependency repos beside it and run the release-profile test.

```sh
daomai build tests/test_binformat.tg --path . --path ../tigr-bytesutil --path ../tigr-bytesutil/bytes_utils/exports --release -o module-test
./module-test
```

On Windows use `module-test.exe` for the output and executable. Verified native hosts: windows-x64, linux-x64.

## Metadata and license

[update.json](update.json) records the release ZIP, SHA-256, public imports and dependencies.

[LICENSE](LICENSE)

## API reference

Import each symbol with `from tigr_binformat import <name>`. Offsets in the varint readers count bytes, even though the input strings use two hexadecimal characters per byte.

| API | Behavior |
| --- | --- |
| `encode_varint(value)` | Encode a nonnegative integer as a protobuf base-128 varint. |
| `encode_varint_i32_wire(value)` | Encode a plain protobuf `int32`, including the 10-byte encoding for negative values. |
| `varint_len_at(hex_str, pos)` | Count the bytes of a complete varint starting at `pos`. |
| `varint_value_at(hex_str, pos)` | Decode a complete varint starting at `pos`. |
| `WIRE_VARINT`, `WIRE_LENGTH_DELIMITED` | Wire type constants `0` and `2`. |
| `make_tag(field_number, wire_type)` | Pack a valid protobuf field number and wire type into an integer tag. |
| `encode_tag(field_number, wire_type)` | Encode the packed tag as a varint. |
| `encode_varint_field(field_number, value)` | Encode a tag and plain `int32` value, omitting the field when the value is zero. |
| `encode_string_field(field_number, value)` | Encode a tag, UTF-8 byte length and UTF-8 payload, omitting an empty string. |
| `Person(name, id, email)` | Hold the bundled schema's fields `name` (1), `id` (2) and `email` (3). |
| `person_serialize_to_string(p)` | Serialize the supported `Person` fields to hex-encoded wire bytes. |
| `person_wire_is_well_formed(hex_str)` | Check supported wire types and field lengths for already framed input. |
| `person_parse_from_string(hex_str)` | Decode the supported fields from a trusted, complete wire message. Missing fields retain their empty or zero defaults. |

Pass complete lowercase hexadecimal input. The varint readers expect a terminating byte. The message checker does not validate raw hex or arbitrary untrusted protobuf input.


## Module map

See [MODULE_MAP.md](MODULE_MAP.md) for source ownership, public API signatures and import/dependency edges.

