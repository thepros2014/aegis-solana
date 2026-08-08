# Aegis Microkernel API (`aegis-api`) 🛡️⚡

The microkernel interface and security trait definitions for the **Aegis AI Agent Framework**.

This repository branch (`api`) provides core trait interfaces for tool execution, cryptographic audit receipts, policy enforcement, durable memory logging, and LLM provider interfaces.

---

## 🛠️ Traits & Types

- **`Tool`**: Interface for fail-closed, zero-trust AI tools.
- **`ToolContext`**: Execution context carrying persistent Ed25519 identity key bytes.
- **`ToolResult`**: Standardized execution result with output, error reporting, and optional cryptographic receipts.
- **`CryptographicReceipt`**: Ed25519 payload signatures for immutable audit trails.
- **`Memory`**: Durable logging interface for tool execution audit trails.
- **`Provider`**: Microkernel abstraction for LLM tool call generation.

---

## 📦 Usage

Add `aegis-api` to your `Cargo.toml`:

```toml
[dependencies]
aegis-api = "0.1.0"
```

---

## 🧪 Testing

```bash
cargo test --package aegis-api
```

---

## 📄 License

Licensed under the [MIT License](LICENSE). Built for Aegis Labs & Superteam Brasil. 🇧🇷
