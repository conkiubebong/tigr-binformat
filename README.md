# tigr-binformat

Byte-level building blocks for binary formats in Tigr, over byte lists (`list[int]`, each element 0..255):
integers with explicit byte order, 64-bit patterns, IEEE 754 half/single/double conversions, strict UTF-8,
hexadecimal text, and a dynamic value tree (`Value`) that the MessagePack and CBOR codecs share. The 0.1
hexadecimal-string protobuf helpers and the `Person` example are kept for compatibility.

Version 0.2.0 has no dependencies (0.1 needed `tigr-bytesutil`).

## Capabilities

Install with `daomai install tigr-binformat` and import `tigr_binformat`. Verified on Windows x64 and Linux x64.

| Task | Public API |
| --- | --- |
| Write and read 8/16/32/64-bit integers, big- and little-endian, signed and unsigned | `put_u8`, `put_u16_be/le`, `put_u32_be/le`, `put_u64_be/le`, `get_u8`, `get_u16_be/le`, `get_u32_be/le`, `get_u64_be/le`, `get_i8`, `get_i16_be/le`, `get_i32_be/le`, `get_i64_be/le` |
| Compute with 64-bit patterns without trapping; print and parse them as unsigned | `shl64`, `shr64_logical`, `wrap_add64`, `wrap_sub64`, `wrap_mul64`, `u64_less`, `u64_to_text`, `u64_from_text`, `u64_text_ok`, `join_u32` |
| Convert between floats and their IEEE bits; widen half and single exactly; test exact narrowing | `f64_bits`, `f64_from_bits`, `f32_to_bits`, `f32_of_bits`, `f16_to_f64_bits`, `f32_to_f64_bits`, `f64_to_f16_bits_exact`, `f64_to_f32_bits_exact` |
| Validate and convert UTF-8, keeping NUL | `utf8_valid`, `utf8_encode`, `utf8_decode` |
| Hexadecimal text | `bytes_to_hex`, `hex_to_bytes`, `hex_valid` |
| Build, compare and print dynamic values | `Value`, `v_nil`, `v_bool`, `v_int`, `v_uint`, `v_negbig`, `v_f64`, `v_f64_bits`, `v_f32_bits`, `v_str`, `v_str_bytes`, `v_bytes`, `v_array`, `v_map`, `v_ext`, `v_tag`, `v_simple`, `array_push`, `map_put`, `map_get_str`, `value_eq`, `value_to_text`, `value_from_text` |
| 0.1 helpers | `encode_varint`, `encode_varint_i32_wire`, `varint_len_at`, `varint_value_at`, `make_tag`, `encode_tag`, `encode_varint_field`, `encode_string_field`, `Person`, `person_*`, `byte_to_hex`, `hex_to_byte_at`, `hex_byte_len`, `str_to_hex`, `hex_to_str` |

## Example

```tigr
import tigr_binformat as bf

out = []
bf.put_u32_be(out, 305419896)
bf.put_u16_le(out, 4660)
print(bf.bytes_to_hex(out))                      # 123456783412

# 1.5 as binary64, and the shortest IEEE width that holds a value exactly
bits = bf.f64_bits(1.5)
assert bf.f64_to_f16_bits_exact(bits) == 15872   # fits binary16
assert bf.f64_to_f16_bits_exact(bf.f64_bits(1.1)) == -1

v = bf.v_map()
bf.map_put(v, bf.v_str("id"), bf.v_uint(-1))     # 2**64-1
print(bf.value_to_text(v))                       # M1 s6964 u18446744073709551615
```

## Design

* **Byte lists, explicit order.** Every reader takes `(data, pos)` and every writer appends to a list; the
  caller checks `pos + width <= len(data)`. No hidden cursor, no exceptions.
* **64-bit patterns.** `int` is signed 64-bit and `<<` traps on overflow. The `wrap_*`/`shl64` functions are
  pure integer code (no fixed-width types), so they also work in the Linux native pipeline.
* **One value per number.** `K_INT` holds anything that fits `i64`; `K_UINT` holds 2**63..2**64-1 as a bit
  pattern; `K_NEGBIG` holds CBOR's negative integers below -2**63. Floats are stored as bits (`K_F32`,
  `K_F64`), so NaN payloads and -0.0 survive. Text is stored as bytes (`K_STR`), so a decoder can carry ill-formed
  UTF-8 and the application decides (`text_is_valid`). Maps are ordered pair lists; repeats are kept.
* **Build values with the `v_*` constructors.** Scalar nodes share empty lists to be three times cheaper to
  create; `array_push` and `map_put` ignore any value that is not an array or map.
* **Notation.** `value_to_text` writes one line of prefix tokens (`N T F i<dec> u<dec> m<dec> f<hex> d<hex>
  s<hex> b<hex> A<n> M<n> X<tag> E<type>:<hex> P<n>`), deterministic and invertible by `value_from_text`. The
  differential tests of the codecs use it to compare Tigr with Rust and Go values.

## Test

```sh
daomai run --path . tests/test_binformat.tg      # 82 checks
```

Linux x64: the same test cross-built with `--target linux-x64` passes in WSL Debian.

## Migration from 0.1

No name was removed or changed. The module is now a package (`tigr_binformat/__init__.tg`); the import name is
unchanged. The five functions that used to come from `tigr-bytesutil` (`byte_to_hex`, `hex_to_byte_at`,
`hex_byte_len`, `str_to_hex`, `hex_to_str`) are defined in this module with the same behavior, so the
dependency on `tigr-bytesutil` is gone. For real protobuf messages use `tigr-protobuf`.

## Origin

Written for this repository from the IEEE 754, RFC 3629 (UTF-8) and protobuf encoding specifications. No third-party
code. Licensed under [MIT](LICENSE). See [MODULE_MAP.md](MODULE_MAP.md).
