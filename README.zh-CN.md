# msgpack

纯 Lin（`[pure]`）MessagePack 与 CBOR 编解码及 JSON 互转库。

## 特性

- **零 FFI、全文件 `<= 535L`**（按语义拆分为 `msgpack` / `utf8` / `encode` / `decode` / `cbor_codec` / `json_codec`）。
- **SemVer 安全**：依赖已放宽为 `"lin-community/bytes" = ">=0.3.1"`。
- **安全注释完备**：4 处 IEEE-754 位重解释均附 `// SAFETY:` 契约。

## 安装与验证

```bash
lin add lin-community/msgpack
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
