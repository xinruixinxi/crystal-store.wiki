# Python 实战：ColPali / ColQwen2 多模态文档检索

用 **ColPali / ColQwen2** 给 PDF 页面、财报表格、工程图纸建索引时，最头疼的不是模型推理，而是**存储爆炸**：一页文档通常输出 `64` 到 `1024` 个 `128` 维 patch 向量（FP32 占 `32 KB – 512 KB / 页`），10 万页文档光内存就能吃掉 50 GB。

CrystalStore 的 `MultiVecIndex` 对每个视觉 patch 做 **1-bit RaBitQ + 正交旋转压缩**，把每页内存压低 **`21.3×`**，并用纯 Rust 硬件 POPCNT 跑标准 **MaxSim 延迟交互打分**：

$$\text{MaxSim}(Q, D) = \frac{1}{|Q|} \sum_{q \in Q} \max_{p \in D} \langle q, p \rangle$$

---

## 1. 完整可运行代码

```python
import math
from crystal_store import MultiVecIndex


def unit_vec(seed: int, dims: int = 128):
    """替换为 ColPali / ColQwen2 导出的 patch 向量（shape: [num_patches, 128], float32）。"""
    s = (seed * 6364136223846793005 + 1442695040888963407) & ((1 << 64) - 1)
    vals = []
    for _ in range(dims):
        s = (s * 6364136223846793005 + 1442695040888963407) & ((1 << 64) - 1)
        vals.append(((s >> 33) / float(1 << 31)) * 2.0 - 1.0)
    norm = math.sqrt(sum(v * v for v in vals)) or 1.0
    return [v / norm for v in vals]


DIMS = 128
PAGES = 20
PATCHES_PER_PAGE = 64

with MultiVecIndex(dims=DIMS) as mv:
    target_patches = None
    for page_id in range(1, PAGES + 1):
        patches = [unit_vec(page_id * 1000 + p, DIMS) for p in range(PATCHES_PER_PAGE)]
        if page_id == 14:
            target_patches = patches
        # 也支持直接传二维 numpy.ndarray(shape=(num_patches, 128), dtype=np.float32)
        mv.push_document(doc_id=page_id, patches=patches)

    st = mv.stats()
    print(f"[1] 已索引多模态文档页: {st.docs} pages x {PATCHES_PER_PAGE} patches x {DIMS}d")
    print(f"    原始 FP32 占用 : {st.raw_fp32_bytes / 1024:.1f} KiB")
    print(f"    1-bit 压缩占用 : {st.compressed_bytes / 1024:.1f} KiB  (压缩比 {st.compression_ratio:.1f}x)")

    # 模拟 8 个查询 Token 匹配第 14 页里的局部图表区域
    query_tokens = [target_patches[i] for i in (3, 11, 19, 27, 35, 42, 51, 60)]
    res = mv.search_maxsim(query_tokens, top_k=3)
    print(f"\n[2] ColPali MaxSim 延迟交互检索 ({res.latency_ms:.3f} ms | 扫描 patch={res.patches_scanned}):")
    for rank, hit in enumerate(res.hits, 1):
        print(f"    #{rank} page_id={hit.doc_id:<2d} | maxsim={hit.score:.4f} | patches={hit.patch_count}")
```

### 真实运行结果截图

![ColPali MultiVecIndex MaxSim 实跑截图](images/04_colpali_multivec_maxsim.png)

---

## 2. 直接传 2D NumPy 张量（对接 PyTorch / ColPali 输出）

如果你是用 `colpali-engine` 或 `transformers` 推理出来的 PyTorch Tensor，转一次 `numpy` 连续 `float32` 就能零拷贝塞进去：

```python
import numpy as np
from crystal_store import MultiVecIndex

# 假设 page_emb 是 PyTorch tensor，shape = (1030, 128)
patches_f32 = np.ascontiguousarray(page_emb.detach().cpu().float().numpy(), dtype=np.float32)
query_f32 = np.ascontiguousarray(query_emb.detach().cpu().float().numpy(), dtype=np.float32)

with MultiVecIndex(dims=128) as mv:
    mv.push_document(doc_id=page_num, patches=patches_f32)
    report = mv.search_maxsim(query_f32, top_k=5)
```

---

## 3. 什么时候该配合 `CrystalDb` 两阶段检索？

`MultiVecIndex` 扫描是线性遍历所有已注册页的压缩 patch（200 页 × 64 patch 实测 `1.98 ms`，单核）。如果文档库超过 **5 万页**，推荐标准两阶段漏斗：
1. 先用 `CrystalDb`（BM25 / HDC / 整页单向量 ANN）在毫秒级粗召回 Top-200 候选页；
2. 再只把这 200 页送入 `MultiVecIndex` 做精细的视觉局部 `MaxSim` 重排。

既省 21 倍内存，又能把全链路延迟稳在 10 ms 以内。
