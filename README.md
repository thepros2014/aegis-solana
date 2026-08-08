# Aegis Commerce Plugin (`aegis-commerce`) 🧾🇧🇷

Automated Payment Processor & Dual-Currency Tax Accounting plugin for the **Aegis AI Agent Framework**.

This repository branch (`plugin/commerce`) contains the WASM plugin component for dual-currency (USDC & PIX/BRL) settlement logging, IRS-ready CSV tax exports, and JSONL flat-file audit ledgers.

---

## 🛠️ WASM Compilation

```bash
rustup target add wasm32-wasip2
cargo build --release --package aegis-commerce --target wasm32-wasip2
```

---

## 🧪 Testing

```bash
cargo test --package aegis-commerce
```

---

## 📄 License

Licensed under the [MIT License](LICENSE). Built for Aegis Labs & Superteam Brasil. 🇧🇷
