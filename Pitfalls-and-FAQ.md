> **简体中文** | [English FAQ](EN-FAQ)

# 避坑指南与常见问题（什么时候别用 CrystalStore）

工程选型最怕踩“文档只报喜不报忧”的坑。下面把 CrystalStore 目前真实的局限、容易踩的雷以及对应的规避做法摊开讲清楚。

---

## 1. 先说清楚：哪 4 种场景**不要**用 CrystalStore？

1. **需要多节点高可用集群 / Raft 强一致共识**：开源核心定位是单机 / 边缘嵌入式数据库，不内置 Multi-Raft 分布式共识与跨机分片调度（企业分布式能力通过 SPI 扩展层实现，不放在开源单文件里）。这类场景直接选 Qdrant / Milvus / Elasticsearch。
2. **每秒上万次单行随机 UPDATE / 复杂 SQL JOIN 事务**：`crystal-lsm` 的分片落盘即不可变，更新靠墓碑覆盖或 `compact`，不是 OLTP 关系数据库。交易账务请用 PostgreSQL / SQLite。
3. **不想自己跑 Embedding 模型，指望库里自带大模型权重**：为了保持 `473 KiB` 体积和 `0 MB VRAM`，CrystalStore 不捆绑任何神经网络权重。如果你需要完全无模型的浅层模糊语义，可以用内置 `crystal-hdc`；如果需要跨语种深度抽象语义，必须由外部模型（Ollama / BGE-M3 / OpenAI / ColPali）算好向量再导入。
4. **强合规审计要求必须使用经过独立第三方认证的密码学库**：内置纯 Rust `XChaCha20-Poly1305` 与 `HKDF-SHA256` 已通过全部 RFC 测试向量，但尚未完成外部第三方机构正式审计。强金融/密评场景请通过 `AeadCipher` / `KeyProvider` SPI 替换为贵司合规实现。

---

## 2. 实际使用中最容易踩的 6 个坑

### 坑 1：单命名空间 `CrystalVault` 塞进去几十万条记录，写入越来越慢
- **原因**：`CrystalVault` 为了保证磁盘零明文和原子防损坏，每次写入/更新会原子重写该命名空间的加密归档，适合**单命名空间 1 万条以内**的私有高敏记录。
- **解法**：
  - 静态海量语料（十万～千万级）放进 `CrystalDb.ingest_docs()`（走不可变 LSM 分片，写入 `72K–79K docs/s`）；
  - 私有热数据按**租户 / 项目 / 用户**拆分成独立 `namespace`（例如 `tenant_a`、`tenant_b`），还能顺带实现按租户 1 秒独立密码学销毁。

### 坑 2：主密钥 `master.key` 丢了，能不能找回数据？
- **答案：绝对不能。**
- 没有后门、没有云端托管。如果 `master.key` 或 Vault 的 `.salt` 文件丢失，哪怕源码全在你手里，加密数据也无法恢复。
- **建议**：把 `master.key` 存放在数据目录之外的独立加密位置并做离线备份，避免随临时目录一起被 `rm -rf`。

### 坑 3：建 10 万条 1024 维 4-bit Vamana 图耗时比预期长
- **原因**：当前 `v0.5.0` 的 Vamana 构图是**单核纯标量 Rust**（0 外部依赖、零 SIMD 汇编），实测 `10K × 1024d` 4-bit 构图约 `35.8 s`（1-bit 约 `10 s`）。
- **解法**：
  - 5 万条以内离线建一次索引落盘，之后打开查询是毫秒级（`0.65 ms` 内存 / `1.93 ms` 磁盘）；
  - 超过 10 万条时，如对构图速度敏感，可按业务目录拆分成多个 `.cvec.scryp` 索引并行构建，或通过 Rust `VectorScorer` SPI 挂载 AVX-512 / NEON / CUDA（多核并行构图也已列入 `v0.6.0` 路线图）。

### 坑 4：小数据量（如 2,000 条高维均匀随机向量）跑 4-bit Vamana 召回率不如预期
- **现象**：纯均匀随机分布下每个向量彼此近似正交，小规模图搜索步数偏小（如 `ef_search=48`）容易提前收敛。
- **解法**：
  - 真实 Embedding（BGE-M3 / OpenAI / Qwen3）具有明显语义聚类特征，默认 `ef_search=64, oversample=4` 即可达到 `99–100% Recall@10`；
  - 若遇到极端离散分布或向量总数 `< 5,000`，调大 `ef_search=128` 即可，或在 `CrystalAnn` 里直接使用精确量化扫描。

### 坑 5：加密磁盘重排比明文磁盘重排慢（`13.69 ms` vs `1.93 ms`）
- **原因**：不是算法 bug，而是物理代价。零 FP16 内存模式下，一次精排会按需读取 Top-40 个候选向量的 FP16 残差；明文模式直接做 40 次小字节区间读，而 `SCRYP002` 密文模式下必须把命中的 64 KiB 密文块完整读出并跑完 Poly1305 认证才能放行（每块校验 100% 完整性）。
- **权衡建议**：
  - 本地 AI 助手 / 桌面 RAG / 合规隐私检索：`13.69 ms` 远低于大模型首字延迟（500–2000 ms），推荐保持 `ram_only_ann=True` + 全栈加密；
  - 如果追求极限高 QPS（`> 1000 QPS`）且机器内存充足：打开时传 `ram_only_ann=False`，`4-bit` 内存态实测 `0.656 ms`（`1,525 QPS`）。

### 坑 6：Python 传了普通二维 `list[list[float]]`，批量导入感觉慢
- **原因**：几十万条向量如果是嵌套 Python `list`，仅把 Python `float` 对象打包进 C 连续数组就会消耗不少 CPU。
- **解法**：如果你的环境里装了 NumPy，直接传 `np.ascontiguousarray(arr, dtype=np.float32)`，SDK 会自动检测 `__array_interface__` 并走零拷贝指针直传；或者直接导出为 `.fvecs` / `.jsonl` 后调用 `db.attach_embeddings_file()`，解析全在 Rust 里完成。

---

## 3. 常见报错速查

| 报错关键词 | 原因 | 处理方式 |
| :--- | :--- | :--- |
| `SCRYP_TAMPER_DETECTED: authentication tag mismatch` | 1）用错了 `key_file` 或 `namespace`；2）磁盘文件损坏或被篡改 | 先核对 `key_file` 与 `namespace` 是否和写入时完全一致；若一致说明磁盘密文已被破坏，需从备份恢复。 |
| `key file ... must be exactly 32 bytes` | 手工创建的密钥文件包含了换行符（变成 33 字节）或写了 64 位 hex 字符串 | 用 `os.urandom(32)` 写原始 32 字节二进制，或让 `CrystalDb.open` 自动创建新密钥文件。 |
| `Could not locate CrystalStore native library` | 本地源码直接 `PYTHONPATH` 导入但尚未编译 `bindings/python/native` | 直接 `pip install crystal-store` 使用预编译 Wheel，或运行 `cargo build --release --manifest-path bindings/python/native/Cargo.toml`。 |
| Windows `os error 32`（文件被占用） | 另一个进程正在打开同一个 `CrystalDb` / `Vault` 目录写锁 | 确保同目录单写者，或关闭之前的句柄（推荐使用 Python `with CrystalDb.open(...) as db:` 上下文管理器自动关闭）。 |
