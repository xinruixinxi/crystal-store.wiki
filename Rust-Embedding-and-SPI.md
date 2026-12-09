# Rust 原生嵌入与 SPI 扩展

在 Rust 项目里直接嵌入 CrystalStore 有两个优势：
1. **零传递依赖**：五个核心 crate 全部只依赖 Rust `std`，不会给你的工程拖进上百个版本冲突的依赖；
2. **完整访问底层 SPI Trait**：可以直接替换存储介质（`BlockStorage`）、密码学算法（`AeadCipher` / `KeyProvider`）以及向量打分算子（`VectorScorer`），无需 Fork 源码。

---

## 1. 按需引入 Crate（无强制捆绑）

各个 crate 之间保持单向极简依赖，你可以只引统一门面 `crystal-db`，也可以单独引入某个底层引擎：

```toml
[dependencies]
# 推荐：统一门面（Vault + LSM + HDC + ANN 四路 RRF）
crystal-db = { git = "https://github.com/xinruixinxi/crystal-store", tag = "v0.5.0" }

# 或按需单独引入，互不绑架：
# crystal-vault = { git = "https://github.com/xinruixinxi/crystal-store", tag = "v0.5.0" }
# crystal-ann   = { git = "https://github.com/xinruixinxi/crystal-store", tag = "v0.5.0" }
# crystal-lsm   = { git = "https://github.com/xinruixinxi/crystal-store", tag = "v0.5.0" }
# crystal-hdc   = { git = "https://github.com/xinruixinxi/crystal-store", tag = "v0.5.0" }
```

---

## 2. 统一 `CrystalDb` 嵌入示例

下面代码直接摘自仓库内通过 CI 验证的 [`v04_unified_crystal_db_demo.rs`](https://github.com/xinruixinxi/crystal-store/blob/main/crates/crystal-cli/examples/v04_unified_crystal_db_demo.rs)，可直接运行 `cargo run --release --example v04_unified_crystal_db_demo`：

```rust
use crystal_ann::{EnvelopeCrypto, QuantMode};
use crystal_db::{CrystalDb, CrystalDbConfig, UnifiedQuery};
use crystal_lsm::LsmDocInput;
use crystal_vault::{NewRecord, SecretKey};

fn main() -> std::io::Result<()> {
    let key = SecretKey::generate()?;
    let enc = EnvelopeCrypto::from_master(&key, "acme_prod", b"salt_demo_16byte");

    let cfg = CrystalDbConfig::new("acme_prod")
        .with_encryption(enc)
        .with_ram_only_ann(true); // 零 FP16 内存常驻，精排走磁盘密文
    let mut db = CrystalDb::open("./my_rust_db", cfg)?;

    let docs = vec![
        LsmDocInput::new(
            "infra/rpc",
            "Legacy Gateway Timeout Policy",
            "Default gateway timeout is 30 seconds.",
        ),
        LsmDocInput::new(
            "ai/ann",
            "Disk-Backed RaBitQ and Filtered Vamana",
            "Zero-FP16-RAM RaBitQ codes paired with encrypted on-disk FP16 rerank.",
        ),
    ];
    db.ingest_lsm_docs("kb", &docs, 16)?;
    db.rebuild_hdc()?;
    db.attach_embeddings_from_file("./embeddings.jsonl", QuantMode::Rabitq4)?;

    // 私有加密记录屏蔽过时的 doc:1
    db.upsert_private(
        NewRecord::new("infra/rpc", "2026 Timeout Policy", "Timeout reduced to 5s.")
            .with_override_key("doc:1"),
    )?;

    let report = db.query(&UnifiedQuery {
        text: Some("RaBitQ encrypted rerank".into()),
        embedding: None, // 可传入 Some(query_vec) 触发四路 RRF
        category_prefix: None,
        top_k: 5,
        ef_search: 64,
        oversample: 4,
        rrf_k: 60.0,
    })?;
    for hit in &report.hits {
        println!("{:?} doc#{} rrf={:.4} {}", hit.channels, hit.doc_id, hit.rrf_score, hit.title);
    }

    let verify = db.verify_all()?;
    println!("verified: {:?}", verify);
    Ok(())
}
```

---

## 3. 零文件系统 SPI 扩展（自定义 `BlockStorage` + `VectorScorer`）

所有核心加密容器（LSM 冷层、HDC、ANN）都构建在 `crystal_vault::spi` 之上。下面演示如何在**完全不碰本地磁盘**的情况下，把加密向量索引存进 `MemoryBlockStorage`（生产中可替换为 S3 / OSS / 分布式对象存储或 `io_uring`），并注入自定义 `VectorScorer`（可挂载 AVX-512 / NEON / CUDA 硬件算子）：

```rust
use crystal_ann::{
    AnnBuildConfig, CpuRabitqScorer, CrystalAnnIndex, DiskRerankSource, EnvelopeCrypto,
    MemoryBlockStorage, PureRustXChaCha20, Rabitq1Code, Rabitq4Code, RabitqQueryBitPlanes,
    VectorScorer,
};
use crystal_vault::SecretKey;
use std::sync::atomic::{AtomicUsize, Ordering};

struct AuditedScorer {
    coarse_calls: AtomicUsize,
    fp16_calls: AtomicUsize,
}

impl VectorScorer for AuditedScorer {
    fn scorer_name(&self) -> &'static str { "audited_spi_scorer" }

    fn score_rabitq1(&self, q: &RabitqQueryBitPlanes, code: &Rabitq1Code) -> f32 {
        self.coarse_calls.fetch_add(1, Ordering::Relaxed);
        CpuRabitqScorer.score_rabitq1(q, code)
    }

    fn score_rabitq4(&self, rot_q: &[f32], q_sum: f32, code: &Rabitq4Code) -> f32 {
        self.coarse_calls.fetch_add(1, Ordering::Relaxed);
        CpuRabitqScorer.score_rabitq4(rot_q, q_sum, code)
    }

    fn score_fp16_bytes(&self, unit_query: &[f32], fp16_bytes: &[u8]) -> f32 {
        self.fp16_calls.fetch_add(1, Ordering::Relaxed);
        CpuRabitqScorer.score_fp16_bytes(unit_query, fp16_bytes)
    }
}

// 1. 写入内存对象存储（经 SCRYP002 加密）
let mem = MemoryBlockStorage::new();
let cipher = PureRustXChaCha20;
let key = SecretKey::generate()?;
let enc = EnvelopeCrypto::from_master(&key, "zero_fs", b"salt_demo_16byte").with_chunk_size(4096);

let idx = CrystalAnnIndex::build(&AnnBuildConfig::rabitq4(256), &vecs);
idx.save_to_storage(&mem, &cipher, "tenant/vecs.cvec.scryp", Some(&enc))?;

// 2. 以零 FP16 内存模式加载，精排经 read_ranges() 按需解密
let ram_idx = CrystalAnnIndex::load_ram_only_from_storage(&mem, &cipher, "tenant/vecs.cvec.scryp", Some(&enc))?;
assert!(!ram_idx.has_in_ram_fp16());

let scorer = AuditedScorer { coarse_calls: AtomicUsize::new(0), fp16_calls: AtomicUsize::new(0) };
let src = DiskRerankSource { storage: &mem, cipher: &cipher, key: "tenant/vecs.cvec.scryp", encryption: Some(&enc) };
let rep = ram_idx.search_disk_rerank(&query_vec, 5, 64, 4, &src, &scorer)?;
```

---

## 4. 开源与企业扩展二进制互通约定

所有二进制容器（`SCRYP002` / `CRYSHS02` / `CRYSN0S3` / `CRYSHDC1` / `CRYSVEC2`）的算法和编码标识统一划分如下（详见主仓 [`SPEC.md`](https://github.com/xinruixinxi/crystal-store/blob/main/SPEC.md)）：
- **`0x00..=0x7F`**：开源标准编解码（XChaCha20-Poly1305、LZ77 分组冷压缩、RaBitQ 1b/4b 等）；
- **`0x80..=0xFF`**：留给企业内部私有扩展（如 SM4-GCM、HSM/KMS 托管密钥、自定义压缩或硬件算子）。

企业扩展工程只需单向依赖开源核心 crate，无需 Fork 修改开源代码即可保证数据文件 100% 互通。

---

## 5. 仓库自带 5 套可运行 Rust 示例

```bash
cargo run -p crystal-vault --example crud_and_taxonomy
cargo run --example full_wave1_wave2_demo
cargo run --example wave3_hdc_semantic_demo
cargo run --release --example v03_ann_rabitq_multimodal_demo
cargo run --release --example v04_unified_crystal_db_demo
```
