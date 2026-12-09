> [简体中文版](Quickstart) | **English**

# Quickstart (Python, CLI & Rust)

## 1. Python (`pip install crystal-store`)

Works on Python **3.8–3.14** across Windows x64, Linux `manylinux_2_28_x86_64`, macOS Apple Silicon (`arm64`), and macOS Intel (`x86_64`). Zero Python runtime dependencies; zero-copy `numpy.ndarray(dtype=np.float32)` supported automatically if NumPy is present.

```bash
pip install crystal-store
python -c "import crystal_store; print(crystal_store.__version__, crystal_store.native_version())"
```

### Unified `CrystalDb` Example (4-Way RRF + Disk Encrypted Rerank + Tombstone Override)

```python
import os
import tempfile
from pathlib import Path
from crystal_store import CrystalDb

with tempfile.TemporaryDirectory() as tmp:
    key_file = Path(tmp) / "master.key"
    key_file.write_bytes(os.urandom(32))

    with CrystalDb.open(Path(tmp) / "db", namespace="prod", key_file=key_file, ram_only_ann=True) as db:
        db.ingest_docs([
            {"category": "infra/rpc", "title": "2024 Gateway Timeout", "body": "Legacy timeout is 30 seconds."},
            {"category": "ai/ann", "title": "Disk-Backed RaBitQ", "body": "Zero-FP16-RAM + SCRYP002 rerank."},
        ])
        db.rebuild_hdc()

        # Attach real embeddings from OpenAI / Ollama / BGE-M3 (or db.attach_embeddings_file("embs.jsonl"))
        db.attach_embeddings([(1, emb_doc1), (2, emb_doc2)], bits=4)

        # Mask stale public doc:1 across BM25, HDC, and ANN with an encrypted private override
        db.upsert_private(
            category="infra/rpc",
            title="2026 Gateway Timeout Policy",
            body="Timeout tightened to 5s with circuit breaker.",
            override_key="doc:1",
        )

        rep = db.query(text="Gateway Timeout Policy", embedding=query_vec, top_k=5)
        print("suppressed_by_tombstone =", rep.suppressed_by_tombstone)
        for hit in rep.hits:
            print(hit.is_private, hit.doc_id, f"{hit.rrf_score:.4f}", hit.channels, hit.title)

        print("verify_all =", db.verify_all())
```

Real execution output showing 0-FP16-RAM encrypted chunk decryption and tombstone suppression:

![Python CrystalDb 4-Way RRF and Tombstone Override](images/02_python_rag_tombstone.png)

---

## 2. Standalone Vault & 1-Bit Tamper Rejection

```python
from crystal_store import CrystalAnn, CrystalStoreError, CrystalVault

with CrystalVault.open("./vaults", namespace="legal") as v:
    doc_id = v.insert("contracts/nda", "NDA 2026", "Confidential penalty terms.", tags=["nda"])
    print(v.verify())
    receipt = v.crypto_shred()  # ~3-4 ms; overwrites salt + ciphertext
    print("shred receipt sha256:", receipt.receipt_sha256)
```

Real verification showing `SCRYP002` disk header (`0` plaintext matches), `4.14 ms` shred receipt, and immediate Poly1305 rejection after flipping 1 bit:

![SCRYP002 zero plaintext, 1-bit tamper block, and shred receipt](images/03_vault_hex_tamper_shred.png)

---

## 3. Standalone CLI & Offline Rust Build

Download `crystal-v0.5.0-x86_64-pc-windows-msvc.exe` from [Releases](https://github.com/xinruixinxi/crystal-store/releases/latest) or build offline with Rust `1.85+` (0 external crates):

```bash
git clone https://github.com/xinruixinxi/crystal-store.git
cd crystal-store
cargo build --release --bin crystal

# Reproduce all benchmarks locally with zero external datasets
./target/release/crystal bench --docs 20000 --encrypted
./target/release/crystal ann bench --vecs 10000 --dims 1024 --queries 50 --encrypted
```
