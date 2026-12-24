# msgpack

Pure-Lin MessagePack and RFC 8949 CBOR binary serialization codecs with `std.json` interoperability for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Unified Binary Data Model (`Value`)**: `Nil`, `Bool`, `Int(I64)`, `Uint(U64)`, `Float(F64)`, `Str(String)`, `Bin(List[U8])`, `Array(List[Value])`, `Map(List[struct(Value, Value)])`, MessagePack `Ext(I8, List[U8])` (including 32/64/96-bit `Timestamp` `ext -1`), and CBOR `Tag(U64, ^Value)` / `Simple(U8)`, with string-keyed `Get(key)` and arbitrary-key `GetByKey(key)` lookups.
- **Structured Error Model (`MsgpackError`, `MsgpackErrorKind`)**: All fallible public functions return `T ! MsgpackError` with `Eq` and `ToString` implementations and `kind` classified into `InvalidInput`, `Parse`, `LimitExceeded`, or `Unsupported`.
- **Canonical MessagePack Codec (`Encode`, `Decode`, `DecodeAt`)**: shortest wire representation across fixint, `uint8..64`, `int8..64`, IEEE-754 big-endian `float32`/`float64`, `fixstr`/`str8..32`, `bin8..32`, `fixarray`/`array16..32`, `fixmap`/`map16..32`, `fixext1..16`/`ext8..32`, and multi-message streaming via `DecodeAt`, with strict UTF-8, truncation, trailing-byte, and reserved `0xc1` validation.
- **RFC 8949 CBOR Codec (`EncodeCbor`, `DecodeCbor`, `DecodeCborAt`)**: Major types 0..7 including preferred shortest integer and IEEE-754 `float16` (`0xf9`) / `float32` (`0xfa`) / `float64` (`0xfb`) encoding & decoding, semantic tags (major 6), and indefinite-length byte strings, text strings, arrays, and maps (`0x5f`/`0x7f`/`0x9f`/`0xbf` ... `0xff`).
- **`std.json` & RFC 8259 JSON Bridge**: `ToJsonValue`, `FromJsonValue`, `JsonToMsgpack`, `MsgpackToJson`, `JsonToCbor`, and `CborToJson`. On Lin `0.20.0`, `FromJsonValue` reads the value-type `std.json.JsonValue`/`Map[String, JsonValue]` model without pointer boxing, and `ToJsonValue` produces the same value-type model. Strict JSON parsing rejects duplicate keys, malformed syntax, unpaired surrogates, and depth beyond 256.

## Dependencies

零第三方依赖；纯 Lin，仅依赖 lin-community 纯 Lin 包（lin-community/bytes）。

Zero third-party dependencies; pure Lin, with only the pure-Lin `lin-community/bytes` (`0.3.1`) package as a dependency. Public byte/string/hex/UTF-8 helpers (`StringToBytes`, `BytesToString`, `EqualBytes`, `HexEncodeBytes`, `HexDecodeBytes`, `IsValidUtf8Slice`, `IsValidUtf8`) delegate to `lin-community/bytes`. `EqualBytes` is not constant-time and must not be used for MAC, tag, or secret comparisons.

## Performance Notes

- Canonical MessagePack/CBOR encoders compute an exact wire-size estimate and preallocate/`Reserve` output buffers, append scalar headers directly, and copy `bin`/`str`/`ext` payloads in bulk via `AppendSlice`/`AppendAll`; `Encode` stays at ~2 allocations for composite documents.
- CBOR definite-length byte and text decoders bulk-copy through preallocated `List[U8].WithCapacity` / `String.FromBytes(data[a..b])` instead of byte-by-byte builder loops. `HexDecodeBytes` decodes whitespace-tolerant hex directly from the input `String` without an intermediate `List[U8] <-> String` round-trip.
- Key big-endian scalar readers are benchmark-reviewed against `core.bits.ReadU{16,32,64}BE` under Lin `0.20.0`; the unchecked local hot-loop readers are retained because the `Slice[U8]` + `?T` wrapper path measured slower on decode benchmarks. Pure IEEE-754/scalar kernels are `@NoGC`. Byte equality uses native `Slice[U8]` comparison, and JSON object keys are checked for duplicates in both the strict RFC 8259 parser and the `std.json` value bridge.
- Wire compatibility, strict validation, and boundary behavior are covered by the test suite; `@Bench` benchmarks live in `src/msgpack_bench_test.lin` and run via `lin bench .`.

## Installation

```toml
[dependencies]
"lin-community/msgpack" = "0.2.0"
```

```bash
lin fetch
```

Verified with Lin `0.21.0`; `lin fetch` also resolves the pure-Lin `lin-community/bytes >=0.3.1` dependency.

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
