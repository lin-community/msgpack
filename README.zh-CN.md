# msgpack

纯 Lin（`[pure]`）MessagePack 与 CBOR 编解码及 JSON 互转库。

## 特性

- **结构化错误模型（`MsgpackError` / `MsgpackErrorKind`）**：所有可能失败的公开函数均返回 `T ! MsgpackError`（实现 `Eq` 与 `ToString`），按 `InvalidInput`、`Parse`、`LimitExceeded`、`Unsupported` 分类。
- **零 FFI、全文件 `<= 600L`**（按语义拆分为 `msgpack` / `error` / `utf8` / `encode` / `decode` / `cbor_codec` / `json_codec`）。
- **SemVer 安全**：依赖已放宽为 `"lin-community/bytes" = ">=0.3.1"`。
- **安全注释完备**：4 处 IEEE-754 位重解释均附 `// SAFETY:` 契约。

## 安装与验证

```bash
lin add lin-community/msgpack
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v . && lin test --no-cache --race -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
