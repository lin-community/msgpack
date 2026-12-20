# msgpack

Pure-Lin MessagePack and RFC 8949 CBOR binary serialization codecs with `std.json` interoperability for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Unified Binary Data Model (`Value`)**: `Nil`, `Bool`, `Int(I64)`, `Uint(U64)`, `Float(F64)`, `Str(String)`, `Bin(List[U8])`, `Array(List[Value])`, `Map(List[struct(Value, Value)])`, MessagePack `Ext(I8, List[U8])` (including 32/64/96-bit `Timestamp` `ext -1`), and CBOR `Tag(U64, ^Value)` / `Simple(U8)`, with string-keyed `Get(key)` and arbitrary-key `GetByKey(key)` lookups.
- **Canonical MessagePack Codec (`Encode`, `Decode`, `DecodeAt`)**: shortest wire representation across fixint, `uint8..64`, `int8..64`, IEEE-754 big-endian `float32`/`float64`, `fixstr`/`str8..32`, `bin8..32`, `fixarray`/`array16..32`, `fixmap`/`map16..32`, `fixext1..16`/`ext8..32`, and multi-message streaming via `DecodeAt`, with strict UTF-8, truncation, trailing-byte, and reserved `0xc1` validation.
- **RFC 8949 CBOR Codec (`EncodeCbor`, `DecodeCbor`, `DecodeCborAt`)**: Major types 0..7 including preferred shortest integer and IEEE-754 `float16` (`0xf9`) / `float32` (`0xfa`) / `float64` (`0xfb`) encoding & decoding, semantic tags (major 6), and indefinite-length byte strings, text strings, arrays, and maps (`0x5f`/`0x7f`/`0x9f`/`0xbf` ... `0xff`).
- **`std.json` & RFC 8259 JSON Bridge**: `ToJsonValue`, `FromJsonValue`, `JsonToMsgpack`, `MsgpackToJson`, `JsonToCbor`, and `CborToJson`.

## Performance Notes

- Canonical MessagePack/CBOR encoders append scalar headers directly and copy `bin`/`str`/`ext` payloads through `AppendBytes`/`AppendStringBytes`; decoders slice results through `SliceBytes`/`SliceBytesToString`. Because current `std.prelude.List[T]` exposes no reserve/preallocation or bulk-append API, these payload helpers copy one byte at a time via `List.Push` (tracked in workspace `LIN_ISSUES.md` `ISSUE-019`).
- Wire compatibility, strict validation, and boundary behavior are covered by the test suite and `@Bench` benchmarks (`lin bench .`); helpers can switch to bulk copy internally later without changing the public API.

## Installation

```toml
[dependencies]
"lin-community/msgpack" = "0.1.0"
```

```bash
lin fetch
```

## Usage

```lin
import msgpack

pub fun Main() -> I64 {
	let doc = msgpack.FromStringMap([
		.("service", msgpack.Value.Str("lin-gateway")),
		.("seq", msgpack.Value.Int(42)),
		.("ts", msgpack.Timestamp(1700000000, 500000000u32)),
		.("payload", msgpack.Value.Bin([0xDEu8, 0xADu8, 0xBEu8, 0xEFu8])),
	])

	let wire = match msgpack.Encode(doc) {
		.Ok(b) => b
		.Err(_) => return 1
	}
	let decoded = match msgpack.Decode(wire) {
		.Ok(v) => v
		.Err(_) => return 1
	}
	if let .Some(name) = decoded.Get("service") {
		if let .Some(s) = name.AsStr() {
			Println(s) // lin-gateway
		}
	}

	// JSON <-> MessagePack <-> RFC 8949 CBOR
	let mpFromJson = match msgpack.JsonToMsgpack("{\"compact\":true,\"pi\":1.5}") {
		.Ok(b) => b
		.Err(_) => return 1
	}
	let asVal = match msgpack.Decode(mpFromJson) {
		.Ok(v) => v
		.Err(_) => return 1
	}
	let cborBytes = match msgpack.EncodeCbor(asVal) {
		.Ok(b) => b
		.Err(_) => return 1
	}
	let jsonOut = match msgpack.CborToJson(cborBytes) {
		.Ok(s) => s
		.Err(_) => return 1
	}
	Println(jsonOut) // {"compact":true,"pi":1.5}
	0
}
```

## License

Apache-2.0
