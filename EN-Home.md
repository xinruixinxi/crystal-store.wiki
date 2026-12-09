> [简体中文首页](Home) | **English**

<p align="center">
  <img src="images/hero-banner.svg" alt="CrystalStore Banner" width="100%"/>
</p>

# CrystalStore Wiki (English)

CrystalStore is a pure-Rust, zero-external-dependency embedded encrypted knowledge and vector database (`v0.5.0`).

What makes it different in concrete engineering terms:
- **Zero dependencies, tiny footprint**: `0` third-party crates in both workspace and FFI `Cargo.lock`; `pip install crystal-store` ships `473–537 KiB` universal wheels with `0` Python runtime dependencies; standalone Windows CLI is `1.31 MB`.
- **0 MB VRAM & Zero-FP16-RAM ANN**: 788-byte-RAM 64-bucket global router boots 62.39M LSM documents in `228 ms` (`< 200 MB RAM`). `CrystalAnn` stores only compact 1-bit (`30.1×`) or 4-bit (`7.8×`) RaBitQ codes in RAM and fetches top-K FP16 residuals on demand from plaintext or `SCRYP002`-encrypted disk chunks (`100.0% Recall@10` at `1.93 ms` plain / `13.69 ms` encrypted on `10K × 1024d`, 1 CPU core).
- **Zero plaintext on disk + tamper rejection + 1-second crypto-shredding**: Built-in RFC-verified `XChaCha20-Poly1305` + `HKDF-SHA256` (`SCRYP002` seekable 64 KiB chunks). Flipping 1 bit on disk fails AEAD verification immediately. Shredding overwrites salt + ciphertext in `~3–4 ms` and returns a 64-char `SHA-256` receipt.
- **Unified 4-Way RRF**: `CrystalDb` merges Private Encrypted Vault + 3-Tier LSM + 4096-Bit Binary HDC + Disk-Backed Encrypted ANN in one directory, with cross-channel tombstone overrides.

---

## Navigation

| Topic | Page |
| :--- | :--- |
| Install Python wheel, CLI, or build from source in 30s | [EN-Quickstart](EN-Quickstart) |
| Call `crystal_store_ffi` from C / C++ / Go / C# / Node.js / Java | [EN-Multi-Language-FFI](EN-Multi-Language-FFI) |
| Explicit limitations, pitfalls, and troubleshooting | [EN-FAQ](EN-FAQ) |
| Full Chinese cookbooks (RAG + Ollama, ColPali MaxSim, Rust SPI, Benchmarks) | [中文首页](Home) |

---

## Real Output Preview

Fresh virtualenv `pip install crystal-store==0.5.0` and local 20K encrypted full-stack benchmark:

![pip install and 20K encrypted bench](images/01_pip_install_and_bench.png)
