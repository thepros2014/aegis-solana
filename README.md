# Aegis Solana WASM Plugin (`aegis-solana`) 🦞⚡

Solana blockchain integration plugin and pure-function risk engine for the **Aegis AI Agent Framework**.

This repository branch (`plugin/solana`) contains the WASM plugin component for Solana token risk analysis, Policy-as-Code spend limit enforcement, and unsigned Solana Pay transaction generation.

---

## 🛠️ WASM Compilation

```bash
rustup target add wasm32-wasip2
cargo build --release --package aegis-solana --target wasm32-wasip2
```

---

## 🧪 Testing

```bash
cargo test --package aegis-solana
```

---

## 📄 License

Licensed under the [MIT License](LICENSE). Built for Aegis Labs & Superteam Brasil. 🇧🇷
