# Aegis Solana Plugin 🛡️⚡

> ℹ️ **Notice: Official Rename**  
> This package and repository was officially renamed from `zeroclaw-solana` / `zeroclaw-api` to **`aegis-solana`** and **`aegis-api`**.

Official WASM (`wasm32-wasip2`) Solana plugin crate and kernel API for the **Aegis AI Agent Framework**.

`aegis-solana` provides zero-trust, fail-closed tools for Solana token risk analysis, Policy-as-Code spend limit enforcement, and unsigned Solana Pay transaction generation.

---

## 🚀 Features

- **Token Risk Engine**: Pure-function evaluation of mint authority, freeze authority, and top-holder concentration.
- **Solana Pay Integration**: Generates unsigned Solana Pay transaction URLs with embedded Semantic Intent (`&message=...`).
- **Policy-as-Code Engine**: In-line validation of maximum spend limits (`MAX_SPEND=<amount>`) prior to transaction payload generation.
- **Strict WASM Runtime Support**: Targetable to `wasm32-wasip2` using `waki` HTTP capabilities.
- **Fail-Closed Security**: Missing parameters or policy violations immediately halt execution and log signed Ed25519 receipts.

---

## 🛠️ Building for WASM

To build the WASM component binary for Aegis runtime deployment:

```bash
# Add the WebAssembly target
rustup target add wasm32-wasip2

# Compile release binary
cargo build --release --package aegis-solana --target wasm32-wasip2
```

The output `.wasm` file will be generated at:
`target/wasm32-wasip2/release/aegis_solana.wasm`

---

## 🧪 Testing

Run standard unit tests across the workspace:

```bash
cargo test --workspace
```

---

## 📦 Cargo Package

To generate `.crate` package archives (`aegis-api-0.1.0.crate` and `aegis-solana-0.1.0.crate`):

```bash
cargo package --workspace
```

---

## 📄 License

Licensed under the [MIT License](LICENSE). Built for Superteam Brasil × Aegis Labs. 🇧🇷
