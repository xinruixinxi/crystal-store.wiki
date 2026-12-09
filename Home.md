> **简体中文** | [English Guide](EN-Home)

<p align="center">
  <img src="images/hero-banner.svg" alt="CrystalStore Banner" width="100%"/>
</p>

# CrystalStore 实战文档

CrystalStore 是一个纯 Rust、零外部依赖的嵌入式加密知识与向量存储引擎，核心特点就四条：

1. **零外部依赖、极小体积**：主仓和 FFI 层 `Cargo.lock` 都是 `0` 个第三方 crate；Python 包 `pip install crystal-store` 的 Wheel 仅 `473–537 KiB`（0 Python 运行时依赖），Windows 五引擎合一 CLI 单文件 `1.31 MB`。
2. **0 MB VRAM、低内存**：内置 788 字节常驻内存的 64 桶全局路由器（6,239 万文档冷启动实测 `228 ms`、内存 `< 200 MB`）；向量索引支持 1-bit（`30.1×` 压缩）/ 4-bit（`7.8×` 压缩）RaBitQ，且默认**不在内存常驻 FP16 原始向量**，精排直接按需从磁盘/密文块随机读。
3. **落盘即加密、可按需解密、可 1 秒销毁**：内置通过官方 RFC 测试向量的 `XChaCha20-Poly1305` + `HKDF-SHA256`（`SCRYP002` 容器），改坏磁盘上任意 1 个 bit 都会在解密/校验时直接报错拒绝；销毁命名空间实测 `~3–4 ms` 并输出 `SHA-256` 审计回执。
4. **四路融合而不是拼凑脚本**：统一门面 `CrystalDb` 把「私有加密 Vault + 三层不可变 LSM + 4096-bit 超维语义 HDC + 磁盘密文重排 ANN」放在一个目录下做 4 路 RRF 排序，并支持用私有加密记录屏蔽过时的公域文档（跨 BM25 / HDC / ANN 全部通道生效）。

---

## 按你的开发语言与需求直接进

| 你现在想做什么 | 直接看这一页 | 当前支持层级 |
| :--- | :--- | :--- |
| 30 秒装完跑一次压测，确认能不能在自己机器跑起来 | [30 秒安装与实跑验证](Quickstart) | 官方支持 |
| Python 接入 Ollama / OpenAI / BGE-M3 做本地加密 RAG 记忆 | [Python 实战：本地 RAG 与私有覆盖](Python-RAG-Cookbook) | 官方 PyPI (`crystal-store`) |
| Python 接入 ColPali / ColQwen2 做 PDF 截图多向量 MaxSim 检索 | [Python 实战：ColPali 多模态检索](ColPali-Multimodal) | 官方 PyPI (`crystal-store`) |
| 存敏感合同 / 客户记录，要求磁盘零明文、防篡改、合规销毁 | [安全实战：零明文、防篡改与 1 秒销毁](Vault-Crypto-Shred) | 官方 PyPI / Rust / CLI |
| Rust 项目里零依赖直接嵌库，或者扩展企业级存储 / 算子 SPI | [Rust 原生嵌入与 SPI 扩展](Rust-Embedding-and-SPI) | 官方原生 Workspace |
| 用 **C / C++ / Go / C# (.NET) / Node.js / Java** 调用 CrystalStore | [多语言调用指南](Multi-Language-FFI) | 原生 C-ABI (`crystal_store_ffi`) / CLI |
| 看真实硬件下的召回率、延迟、内存曲线，并自己在本地复现 | [性能基准与本地复现](Benchmarks-and-Repro) | 一键复现 |
| 先搞清楚什么场景**不适合**用它、容易踩哪些坑 | [避坑指南与常见问题 (FAQ)](Pitfalls-and-FAQ) | 强烈建议先看 |

---

## 跑起来长什么样（本机实跑截图）

下面是全新虚拟环境执行 `pip install crystal-store` 以及本地 2 万文档加密全栈压测的真实输出（未做任何裁剪）：

![pip install 与 2 万文档全栈加密压测实跑](images/01_pip_install_and_bench.png)

---

## 模块结构速览

如果只想要一个目录全托管，直接用 **`CrystalDb`**；如果只需要其中某一个组件，每个引擎都可以拆开单独用：

| 组件 | 适合场景 | Python 入口 | Rust Crate | CLI 子命令 |
| :--- | :--- | :--- | :--- | :--- |
| **统一数据库** | 本地 AI 记忆、私有知识库、混合检索 | `CrystalDb` | `crystal-db` | `crystal db ...` |
| **加密 CRUD 保险箱** | 敏感配置、笔记、客户/合规记录、1 秒销毁 | `CrystalVault` | `crystal-vault` | `crystal vault ...` |
| **三层不可变 LSM** | 百万至数千万文档离线检索与多机合并 | 经 `CrystalDb` | `crystal-lsm` | `crystal lsm ...` |
| **4096-bit 超维语义** | 零权重、0 VRAM、词形/中英模糊召回 | 经 `CrystalDb` | `crystal-hdc` | `crystal hdc ...` |
| **深度 & 多模态 ANN** | 外部大模型向量、过滤检索、ColPali MaxSim | `CrystalAnn` / `MultiVecIndex` | `crystal-ann` | `crystal ann ...` |

---

## 本 Wiki 约定

- 本 Wiki 中所有 Python、Rust、C#（.NET 10）、Node.js、Java 与 CLI 案例代码均已在本机实跑验证，截图直接采自真实命令输出。
- 我们只把当前真实发布的能力写成文档，不虚构未发布的包名；非 Python / Rust 语言的接入方式均如实标注为 C-ABI 动态库调用或 CLI 调用。
- 发现文档与代码不一致、或遇到无法复现的报错，欢迎直接提 [GitHub Issue](https://github.com/xinruixinxi/crystal-store/issues)。
