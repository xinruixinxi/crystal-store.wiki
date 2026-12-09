# 性能基准与本地复现方法

开源项目里的跑分如果不能在用户自己电脑上复现，基本没有参考价值。CrystalStore 把压测器直接编进了 `1.31 MB` 单文件 CLI，**不需要下载任何外部语料**，两条命令就能在你自己的 CPU 和 SSD 上复现全部关键指标。

---

## 1. 一键本地复现命令

```bash
# 1. Vault 加密 + 三层 LSM + 788B 路由器 + 4096-bit HDC + 密码学销毁 + 1-bit 篡改拦截
crystal bench --docs 20000 --encrypted

#    放大到 10 万文档 / 50 万 HDC 向量：
crystal bench --docs 100000 --encrypted
crystal bench --docs 20000 --hdc-vecs 500000 --encrypted

# 2. 10K x 1024d 深度语义 RaBitQ (1b/4b) + 零 FP16 内存磁盘密文重排 + 2% 严苛过滤 + ColPali MaxSim
crystal ann bench --vecs 10000 --dims 1024 --queries 50 --encrypted
```

---

## 2. 基准实测摘要（单核 CPU · Release · 0 MB VRAM）

| 模块 | 测试场景 | 实测指标 |
| :--- | :--- | :--- |
| **`crystal-vault`** | XChaCha20-Poly1305 加解密吞吐 | `220–261.5 MB/s`（纯 Rust 标量实现） |
| **`crystal-vault`** | `SCRYP002` `O(1)` 256B 随机寻址解密 / 销毁 | `~0.70 ms` / `2.80–4.14 ms`（带 `SHA-256` 回执） |
| **`crystal-lsm`** | 写入吞吐（明文 / 冷层加密） | `79.5K docs/s` / `72.1K docs/s`（64 KiB LZ77 `6.10×` 冷压缩） |
| **`crystal-lsm`** | 6,239 万文档冷启动与内存占用 | **`228 ms` 冷启动 / `< 200 MB RAM`**（788 字节 64 桶路由器） |
| **`crystal-hdc`** | 4096-bit 二值超维 POPCNT 扫描 | `512 B/doc` · 峰值 **`20.62M vec/s`**（50 万条 `24.25 ms`） |
| **`crystal-ann`** | `10K × 1024d` 内存态 4-bit RaBitQ + Vamana | **`100.0% Recall@10` @ `0.656 ms`**（`1,525 QPS`） |
| **`crystal-ann`** | `10K × 1024d` **零 FP16 内存**磁盘重排（明文） | **`100.0% Recall@10` @ `1.928 ms`**（`519 QPS`，RAM 中 `0 B` FP16） |
| **`crystal-ann`** | `10K × 1024d` **零 FP16 内存**磁盘重排（`SCRYP002` 密文） | **`100.0% Recall@10` @ `13.69 ms`**（每查询仅按需解密少量 64 KiB 块） |
| **`crystal-ann`** | `10K × 1024d` 1-bit 磁盘重排（极省内存） | `90.0% Recall@10` @ `2.616 ms`（仅 `1.30 MB` RAM，`30.1×` 压缩） |
| **`crystal-ann`** | 2% 严苛条件过滤检索 | **`100.0% Recall@10` @ `0.619 ms`**（自适应零断图） |
| **`crystal-ann`** | ColPali 多向量 MaxSim（200 页 × 64 patch × 128d） | **`21.3×` 压缩**（`0.29 MB` vs `6.25 MB`）· `1.99 ms` · Top-1 `20/20` |

---

## 3. 实测曲线图

### 3.1 RaBitQ 1-Bit / 4-Bit 召回率-QPS 权衡与 ColPali 压缩
<p align="center">
  <img src="images/ann_rabitq_recall_curve.svg" alt="RaBitQ 1-Bit/4-Bit Recall@10 vs QPS and ColPali Compression" width="100%"/>
</p>

### 3.2 10 万至 6,239 万文档内存伸缩曲线（0 MB VRAM）
<p align="center">
  <img src="images/ram_scaling_curve.svg" alt="Memory Scaling Curve 100K to 62.39M Docs" width="100%"/>
</p>

### 3.3 1K – 100K 写入吞吐与延迟实测
<p align="center">
  <img src="images/bench_throughput_latency.svg" alt="Throughput and Latency Scaling" width="100%"/>
</p>

### 3.4 4096-Bit 超维语义 1K – 500K POPCNT 扫描曲线
<p align="center">
  <img src="images/wave3_hdc_comparison.svg" alt="4096-Bit Binary HDC POPCNT Scaling" width="100%"/>
</p>

### 3.5 6,239 万文档落盘结构拆解与能力边界雷达
<p align="center">
  <img src="images/storage_tier_breakdown.svg" alt="On-Disk Breakdown and Capability Radar" width="100%"/>
</p>

> 更详细的竞品对比（Qdrant / Milvus / Elasticsearch / LanceDB / SQLite / FAISS）与选型决策树请直接看主仓 [docs/COMPARISON.md](https://github.com/xinruixinxi/crystal-store/blob/main/docs/COMPARISON.md)（英文版 [docs/COMPARISON.en.md](https://github.com/xinruixinxi/crystal-store/blob/main/docs/COMPARISON.en.md)）。
