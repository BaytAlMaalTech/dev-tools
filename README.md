# dev-tools

> 🛠️ CLI (`sovl`) + Testnet Faucet + Local Devnet

Everything you need to develop against SHARIAH OVERLORD locally.

## Installation

```bash
cargo install sovl --git https://github.com/BaytAlMaalTech/dev-tools
```

## Commands

```
sovl node start|status|peers
sovl tx submit|get|list
sovl ledger block|height|supply
sovl shariah screen|rules|report
sovl zakat calculate|nisab|history
sovl acvp verify|blacklist|stats
sovl devnet start|stop|reset|faucet
sovl keygen dilithium|kyber|node-identity
```

## Quick Start

```bash
# Start local devnet (3 nodes)
sovl devnet start

# Fund test wallet
sovl devnet faucet 0xYourAddress --amount 10000000 --currency IDR

# Submit a halal transaction
sovl tx submit --from 0xYours --to 0xRecipient --amount 500000 --currency IDR --akad Murabahah

# Check Shariah compliance
sovl shariah screen --akad Mudarabah --amount 1000000 --currency IDR

# Calculate Zakat
sovl zakat calculate 0xYourAddress --currency IDR
```

## License

MIT

---
*© 2026 BaytAlMaalTech*
