# msgpack

[English](README.md) | 简体中文

纯 Lin（`[pure]`）MessagePack 与 RFC 8949 CBOR 二进制序列化编解码及 `std.json` 互转库，适用于 [Lin](https://github.com/linlang-dev/lin) 语言。

## 特性

- **统一二进制数据模型（`Value`）**：涵盖 `Nil`、`Bool`、`Int(I64)`、`Uint(U64)`、`Float(F64)`、`Str(String)`、`Bin(List[U8])`、`Array(List[Value])`、`Map(List[struct(Value, Value)])`、MessagePack `Ext(I8, List[U8])`（含 32/64/96 位 `Timestamp` `ext -1`）以及 CBOR `Tag(U64, ^Value)` / `Simple(U8)`，提供字符串键 `Get(key)` 与任意键 `GetByKey(key)` 查找。
- **结构化错误模型（`MsgpackError` / `MsgpackErrorKind`）**：所有可能失败的公开函数均返回 `T ! MsgpackError`（实现 `Eq` 与 `ToString`），按 `InvalidInput`、`Parse`、`LimitExceeded`、`Unsupported` 分类。
- **规范化 MessagePack 编解码（`Encode`、`Decode`、`DecodeAt`）**：输出最短线格式，覆盖 fixint、`uint8..64`、`int8..64`、IEEE-754 大端 `float32`/`float64`、`fixstr`/`str8..32`、`bin8..32`、`fixarray`/`array16..32`、`fixmap`/`map16..32`、`fixext1..16`/`ext8..32` 以及基于 `DecodeAt` 的多消息流式解码；严格校验 UTF-8、截断、尾部多余字节与保留字节 `0xc1`。
- **RFC 8949 CBOR 编解码（`EncodeCbor`、`DecodeCbor`、`DecodeCborAt`）**：支持主类型 0..7、首选最短整数编码、IEEE-754 `float16`（`0xf9`）/`float32`（`0xfa`）/`float64`（`0xfb`）、语义标签（主类型 6）及不定长字节串、文本串、数组与映射（`0x5f`/`0x7f`/`0x9f`/`0xbf` ... `0xff`）。
- **`std.json` 与 RFC 8259 JSON 互转**：提供 `ToJsonValue`、`FromJsonValue`、`JsonToMsgpack`、`MsgpackToJson`、`JsonToCbor` 与 `CborToJson`。在 Lin `0.21.0` 上直接读写值类型 `std.json.JsonValue` / `Map[String, JsonValue]` 模型，避免额外指针装箱；严格 JSON 解析拒绝重复键、非法语法、孤立代理项及超过 256 层的嵌套深度。
- **零 FFI 与清晰源码结构**：按语义拆分为 `msgpack` / `error` / `utf8` / `encode` / `decode` / `cbor_codec` / `json_codec`，IEEE-754 位重解释均附 `// SAFETY:` 契约。

## 依赖说明

零第三方依赖；纯 Lin，仅依赖纯 Lin 包 `lin-community/bytes`（`>=0.3.1`）。公开的字节/字符串/Hex/UTF-8 辅助函数（`StringToBytes`、`BytesToString`、`EqualBytes`、`HexEncodeBytes`、`HexDecodeBytes`、`IsValidUtf8Slice`、`IsValidUtf8`）委托给 `lin-community/bytes`。注意 `EqualBytes` 不是恒定时间比较，请勿用于 MAC、标签或密钥比对。

## 性能说明

- 规范化 MessagePack/CBOR 编码器会预先精确估算线格式长度并预分配/`Reserve` 输出缓冲，标量头直接追加、`bin`/`str`/`ext` 载荷通过 `AppendSlice`/`AppendAll` 批量拷贝，复合文档 `Encode` 维持约 2 次分配。
- CBOR 定长字节串与文本解码通过预分配 `List[U8].WithCapacity` / `String.FromBytes(data[a..b])` 批量拷贝。`HexDecodeBytes` 直接从输入 `String` 解码，避免多余的 `List[U8] <-> String` 往返。
- 大端标量读取经基准对比后保留无多余包装的热循环实现；纯 IEEE-754 与标量内核标注 `@NoGC`；严格 RFC 8259 解析器与 `std.json` 桥接均校验重复对象键。
- `@Bench` 基准用例位于 `src/msgpack_bench_test.lin`，可通过 `lin bench .` 运行。

## 安装

```toml
[dependencies]
"lin-community/msgpack" = "0.2.0"
```

```bash
lin fetch
```

要求 Lin `>=0.21.0`；`lin fetch` 会一并解析纯 Lin 依赖 `lin-community/bytes >=0.3.1`。

## 使用示例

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

## 验证与测试

```bash
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v . && lin test --no-cache --race -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
