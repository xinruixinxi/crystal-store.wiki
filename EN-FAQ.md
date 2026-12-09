> [简体中文版](Pitfalls-and-FAQ) | **English**

# Trade-offs, Pitfalls & FAQ

## When NOT to Use CrystalStore

1. **Multi-node HA clusters / distributed consensus**: The open-source core is an embedded single-node engine (no built-in Multi-Raft). If you need distributed replication out of the box, use Qdrant, Milvus, or Elasticsearch.
2. **High-QPS row-level OLTP mutations / SQL joins**: `crystal-lsm` shards are immutable on disk (updates happen via tombstone overrides or compaction). Use PostgreSQL or SQLite for transactional tables.
3. **Built-in neural embedding inference**: CrystalStore intentionally ships zero neural weights to stay `473 KiB` and `0 MB VRAM`. Pair it with Ollama, OpenAI, BGE-M3, or ColPali for dense semantic/multimodal vectors (or use built-in `crystal-hdc` for zero-model lexical/fuzzy recall).
4. **Externally audited cryptography mandate**: Our pure-Rust `XChaCha20-Poly1305` and `HKDF-SHA256` pass all official RFC vectors, but have not yet undergone an independent third-party cryptographic audit (see [SECURITY.md](https://github.com/xinruixinxi/crystal-store/blob/main/SECURITY.md)). Regulated deployments can plug in HSM/KMS/OpenSSL via the `AeadCipher` and `KeyProvider` SPI traits.

---

## Common Pitfalls

- **Putting 100K+ records in a single `CrystalVault` namespace**: Vault atomically re-encrypts the namespace archive on mutation to guarantee zero plaintext on disk. Keep each namespace under ~10K private docs (split namespaces per tenant/project), and put large static corpora in `CrystalDb.ingest_docs()` (LSM shards).
- **Losing `master.key` or `.salt`**: There is no recovery backdoor. Keep `master.key` outside the database directory with offline backup.
- **Single-core Vamana build time**: `10K × 1024d` 4-bit Vamana build takes `~35.8 s` on 1 scalar CPU core (`~10 s` for 1-bit). Multi-core parallel graph construction is planned for `v0.6.0`; meanwhile shard large corpora or plug SIMD/GPU scoring via `VectorScorer` SPI.
- **Encrypted vs plaintext disk rerank latency (`13.69 ms` vs `1.93 ms`)**: Expected physics. Plaintext disk rerank reads tiny FP16 slices; `SCRYP002` must read and Poly1305-authenticate each touched 64 KiB chunk. If you have enough RAM and need `> 1,000 QPS`, open with `ram_only_ann=False` (`0.656 ms` / `1,525 QPS`).
- **Passing nested Python `list[list[float]]` for 100K+ vectors**: Pass contiguous `np.ascontiguousarray(mat, dtype=np.float32)` for zero-copy pointer passing, or stream `.jsonl` / `.fvecs` directly via `db.attach_embeddings_file()`.
