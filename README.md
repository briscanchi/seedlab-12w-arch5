# seedlab-12w

`seedlab-12w` is a cross-platform 12 word seed phrase generator with balance verification for BIP39 mnemonic testing and authorized wallet audits. It ships as a single native executable with no Python or Node.js runtime dependencies.

## Download

| Platform | Archive | Link |
| --- | --- | --- |
| Windows | zip | [Download](../../releases/latest/download/seedlab-12w-v2.0.0-win-x86_64.zip) |
| macOS | zip | [Download](../../releases/latest/download/seedlab-12w-v2.0.0_darwin_universal.zip) |
| Linux | tar.gz | [Download](../../releases/latest/download/seedlab-12w-v2.0.0_linux_amd64.tar.gz) |

## Preview

<img src="assets/seedlab-work1-d94777.jpg" width="670" alt="seedlab-12w main runtime view">

The runtime view displays active BIP39 mnemonic generation, derived BIP44/BIP84 addresses, and live balance screening throughput.

Each batch updates worker concurrency metrics and total checked addresses in real time.

## Features

### OS CSPRNG Entropy
Generates 128-bit BIP39 12-word mnemonics with valid checksums and optional passphrase support.
Each run initializes fresh cryptographic state with zero weak PRNG seeding.

### Multi-Chain BIP44, BIP49, and BIP84
Derives Bitcoin (Legacy, P2SH-SegWit, Native SegWit), Ethereum, Litecoin, Dogecoin, and BSC addresses in one pass.
Supports configurable derivation depth and hardened account indices.

### Encrypted Audit Output
Writes positive-balance findings to `found_wallets.txt` encrypted with AES-256-GCM and Argon2id key derivation.
Plaintext secrets are never flushed to disk without user confirmation.

### Resumable Checkpoints
Saves session progress automatically so long audit runs can resume cleanly after interruption.

## Getting Started

1. Download and extract the archive for Windows, macOS, or Linux.
2. Open a terminal in the extracted folder and run `./seedlab-12w --help` (or `.\seedlab-12w.exe --help` on Windows).
3. Start an audit with `./seedlab-12w --words 12 --purpose 44,84 --probe`.
4. Review confirmed hits in the encrypted `found_wallets.txt` log.

See [docs/quickstart.md](docs/quickstart.md) for deterministic test-vector flags and Linux `ulimit` tuning.

## Screenshots

| Runtime | Output |
| --- | --- |
| <img src="assets/seedlab-work2-5ec888.webp" width="340" alt="seedlab-12w Linux"> | <img src="assets/seedlab-work3-8ac972.jpg" width="360" alt="seedlab-12w macOS"> |
| <img src="assets/seedlab-result1-c2e1be.jpg" width="350" alt="seedlab-12w positive balance log"> | |

Left: multi-path derivation status. Right: confirmed balance match written to the encrypted output log.

## Limitations

Entropy generation and key derivation execute locally offline; balance checks require network access to blockchain endpoints.

Use exclusively for cryptographic research, deterministic test vectors, and wallets you own or are authorized to audit.

Released under the [MIT License](LICENSE).