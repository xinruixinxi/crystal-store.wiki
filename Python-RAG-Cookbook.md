> **简体中文** | [English Quickstart](EN-Quickstart)

# Python 实战：本地 RAG、外部向量与私有覆盖

这是最常见的落地场景：你有一批团队技术文档或代码手册（公域/静态语料），同时业务规范会随时变更，而且新规范属于内部保密信息，**必须把过时的旧文档从搜索结果里彻底顶掉**。

传统的做法往往是“向量库一套 + 全文检索引擎一套 + SQLite/Redis 存权限和黑名单”，同步和删改非常折腾。用 `CrystalDb` 只需要一个本地目录。

---

## 1. 完整可运行案例（零外部依赖，复制即跑）

下面这段脚本完整演示：
1. 开启全栈 `SCRYP002` 加密与 `ram_only_ann=True`（内存里 **0 字节 FP16 原始向量**）；
2. 导入文档、构建 0-VRAM 4096-bit HDC、挂载 4-bit RaBitQ 向量；
3. 覆盖前检索：命中 `2024 旧版 RPC 网关超时配置`（`BM25 + HDC + ANN` 三路同时命中）；
4. 用 `upsert_private(..., override_key="doc:1")` 写入 `2026 新版规范`；
5. 覆盖后检索：旧文档被墓碑跨通道拦截，新版加密规范排第 1；
6. 调用 `verify_all()` 做全栈密码学与 CRC32C 校验。

```python
import math
import os
import tempfile
from pathlib import Path
from crystal_store import CrystalDb


def unit_vec(seed: int, dims: int = 256):
    """演示用确定性单位向量；生产环境直接替换为下方 Ollama / OpenAI / BGE-M3 输出。"""
    s = (seed * 6364136223846793005 + 1442695040888963407) & ((1 << 64) - 1)
    vals = []
    for _ in range(dims):
        s = (s * 6364136223846793005 + 1442695040888963407) & ((1 << 64) - 1)
        vals.append(((s >> 33) / float(1 << 31)) * 2.0 - 1.0)
    norm = math.sqrt(sum(v * v for v in vals)) or 1.0
    return [v / norm for v in vals]


with tempfile.TemporaryDirectory() as tmp:
    db_dir = Path(tmp) / "acme_kb"
    key_file = Path(tmp) / "master.key"
    key_file.write_bytes(os.urandom(32))  # 生产环境请妥善保管并独立备份此 32 字节主密钥

    with CrystalDb.open(
        db_dir,
        namespace="acme_prod",
        key_file=key_file,
        ram_only_ann=True,  # 关键：FP16 原始向量不进内存，精排走磁盘密文按需读取
    ) as db:
        docs = [
            {
                "category": "infra/gateway",
                "title": "2024 旧版 RPC 网关超时配置",
                "body": "历史微服务网关默认上游超时为 30 秒，无熔断降级机制。",
            },
            {
                "category": "infra/cache",
                "title": "Redis 热点 Key 防击穿规范",
                "body": "核心读接口采用逻辑过期 + 单飞互斥锁，避免缓存雪崩。",
            },
            {
                "category": "ai/retrieval",
                "title": "RaBitQ 4-bit 磁盘密文重排方案",
                "body": "内存仅常驻紧凑量化码，精排阶段按需解密磁盘 FP16 残差。",
            },
            {
                "category": "security/kms",
                "title": "XChaCha20-Poly1305 分块加密与密钥派生",
                "body": "采用 HKDF-SHA256 按命名空间独立派生密钥，64 KiB 分块认证。",
            },
        ]

        ing = db.ingest_docs(docs, source_tag="wiki_handbook", flush_size=32)
        hdc = db.rebuild_hdc()

        # doc_id 从 1 开始依次对应导入文档
        vecs = [(i + 1, unit_vec(100 + i, 256)) for i in range(len(docs))]
        ann = db.attach_embeddings(vecs, bits=4)
        st = db.stats()

        print(f"[1] 入库完成: LSM={ing.docs_ingested} docs | HDC={hdc.vectors_indexed} vecs (encrypted={hdc.encrypted})")
        print(f"[2] 挂载 ANN: {ann.vector_count}x{ann.dims}d {ann.bits}-bit | FP16常驻内存={st.ann_fp16_in_ram} | 量化码仅 {ann.quant_ram_bytes:,} B")

        q_emb = unit_vec(100, 256)
        r1 = db.query(text="RPC 网关 超时 配置", embedding=q_emb, top_k=3)
        print(f"\n[3] 覆盖前检索 ({r1.query_ms:.2f} ms | 磁盘密文解密块={r1.ann_disk_fp16_chunks_decrypted}):")
        for h in r1.hits[:2]:
            tag = "PRIVATE" if h.is_private else "PUBLIC "
            print(f"    - [{tag}] doc#{h.doc_id} rrf={h.rrf_score:.4f} channels={h.channels} | {h.title}")

        # 写入私有加密覆盖，屏蔽过时的公域 doc:1
        db.upsert_private(
            category="infra/gateway",
            title="2026 新版 RPC 网关超时与熔断规范",
            body="网关上游超时收紧至 5 秒，连续 5 次超时自动触发半开熔断。",
            tags=["gateway", "policy-2026"],
            override_key="doc:1",
        )

        r2 = db.query(text="RPC 网关 超时 熔断", embedding=q_emb, top_k=3)
        print(f"\n[4] 私有覆盖后检索 ({r2.query_ms:.2f} ms | 墓碑拦截旧文档={r2.suppressed_by_tombstone}):")
        for h in r2.hits[:2]:
            tag = "PRIVATE" if h.is_private else "PUBLIC "
            print(f"    - [{tag}] doc#{h.doc_id} rrf={h.rrf_score:.4f} channels={h.channels} | {h.title}")

        ver = db.verify_all()
        print(f"\n[5] 全栈密码学校验通过: vault_chunks={ver.vault_chunks_verified}, lsm_shards={ver.lsm_shards_verified}, hdc={ver.hdc_vectors_verified}, ann={ver.ann_vectors_verified}")
```

### 真实运行结果截图

![Python CrystalDb 4 路 RRF 与私有墓碑覆盖实跑截图](images/02_python_rag_tombstone.png)

注意截图中几个关键实测细节：
- `[2]` `FP16常驻内存=False`，4 条 256 维向量在内存里只占 `560 B` 量化码；
- `[3]` 覆盖前检索同时触发 `['BM25', 'HDC', 'ANN']` 三路融合，且 `磁盘密文解密块=1` 证明精排确实是在查询时才从加密文件按需解密；
- `[4]` 覆盖后 `墓碑拦截旧文档=2`，原本排第一的 `2024 旧版 RPC 网关超时配置` 从所有通道消失，私有加密记录自动升至第 1。

---

## 2. 接入真实的 Embedding 模型（Ollama / OpenAI 兼容接口）

CrystalStore 刻意不内置神经网络权重（保持 `473 KiB` 零依赖）。生产中只需把你现有的 Embedding 函数接进去即可。

### 接入本地 Ollama（`bge-m3` / `nomic-embed-text` / `qwen3-embedding`）

只用 Python 标准库 `urllib`，依然不需要装额外 SDK：

```python
import json
import urllib.request
from crystal_store import CrystalDb


def ollama_embed(texts: list[str], model: str = "bge-m3") -> list[list[float]]:
    req = urllib.request.Request(
        "http://127.0.0.1:11434/api/embed",
        data=json.dumps({"model": model, "input": texts}).encode("utf-8"),
        headers={"Content-Type": "application/json"},
    )
    with urllib.request.urlopen(req, timeout=60) as resp:
        return json.loads(resp.read().decode("utf-8"))["embeddings"]


with CrystalDb.open("./kb_ollama", namespace="team", key_file="./master.key") as db:
    docs = [
        {"category": "ops/k8s", "title": "Pod OOMKilled 排查", "body": "检查容器 memory.limit 与 cgroup 监控..."},
        {"category": "ops/db", "title": "PostgreSQL 连接池排障", "body": "PgBouncer transaction 模式下注意 prepared statement..."},
    ]
    db.ingest_docs(docs)
    db.rebuild_hdc()

    embs = ollama_embed([f"{d['title']}\n{d['body']}" for d in docs])
    db.attach_embeddings([(i + 1, e) for i, e in enumerate(embs)], bits=4)

    q = "容器内存爆了怎么查"
    q_vec = ollama_embed([q])[0]
    res = db.query(text=q, embedding=q_vec, top_k=5)
    for hit in res.hits:
        print(f"[{hit.rrf_score:.4f}] {hit.channels} | {hit.title}")
```

### 零拷贝传入 NumPy 数组 & 离线 `.jsonl` / `.fvecs` 批量导入

如果你已经有十几万条离线算好的向量，两种高效用法：

1. **内存里已有 NumPy 矩阵**：确保是 `np.ascontiguousarray(mat, dtype=np.float32)`，`_ffi.py` 会直接取底层 C 指针传给 Rust，不经过 Python float 对象拆箱：

```python
import numpy as np
from crystal_store import CrystalAnn

mat = np.ascontiguousarray(embeddings, dtype=np.float32)  # shape = (N, D)
with CrystalAnn.build([(doc_ids[i], mat[i]) for i in range(len(mat))], bits=4) as idx:
    idx.save("./vectors.cvec.scryp", key_file="./master.key")

# 之后以 Zero-FP16-RAM 模式打开，只把量化码加载进内存
with CrystalAnn.open("./vectors.cvec.scryp", key_file="./master.key", ram_only=True) as idx:
    rep = idx.search(query_f32_ndarray, top_k=10, ef_search=64, oversample=4)
```

2. **直接从标准 `.jsonl` 或 `.fvecs` 文件挂载**（解析全部在 Rust 侧完成，不占 Python 内存）：

```python
# embeddings.jsonl 每行格式: {"id": 1, "vector": [0.012, -0.044, ...]}
db.attach_embeddings_file("./embeddings.jsonl", bits=4)
```

---

## 3. 参数调优经验值

| 参数 | 推荐值 | 说明 |
| :--- | :--- | :--- |
| `bits` | `4`（默认）或 `1` | `4-bit` 内存省 `7.8×`、1 万条以上精度稳在 `99–100%`；内存极紧时用 `1-bit`（省 `30.1×`）并把 `oversample` 调到 `6–8`。 |
| `ram_only_ann` | `True`（默认） | FP16 原始向量不进 RAM，靠磁盘/密文按需精排；如果总向量数不到 5 万且追求亚毫秒（`0.65 ms`），可以改 `False`。 |
| `ef_search` | `64`（默认） | 检索时 Vamana 图搜索宽度。想拉高召回率就调到 `96` 或 `128`，延迟线性略增。 |
| `oversample` | `4`（默认） | 粗排取 `top_k * oversample` 个候选去做 FP16 精排。`4-bit` 下 `4` 就足够；`1-bit` 建议 `6–8`。 |
| `category_prefix` | 如 `"infra/"` | 按路径前缀做目录级过滤，空或 `None` 表示全库检索。 |
