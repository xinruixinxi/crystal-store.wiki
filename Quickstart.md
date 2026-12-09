> **简体中文** | [English Version](EN-Quickstart)

# 30 秒安装与实跑验证

按你的习惯选一种安装方式即可，全部零外部依赖、不需要 Docker、不需要 GPU。

---

## 方式一：Python 一键安装（推荐）

支持 **Python 3.8 – 3.14**，已预编译并发布四个平台的通用 Wheel（单包 `473–537 KiB`，`Requires-Dist: None`）：

- Windows x64 (`win_amd64`)
- Linux x86_64 (`manylinux_2_28_x86_64`，兼容 Ubuntu 20.04+ / Debian 10+ / RHEL 8+ / Docker / Colab)
- macOS Apple Silicon (`macosx_11_0_arm64`)
- macOS Intel (`macosx_10_12_x86_64`)

```bash
pip install crystal-store
```

国内环境若访问默认源较慢，直接走清华镜像源：

```bash
pip install crystal-store -i https://pypi.tuna.tsinghua.edu.cn/simple
```

装完用一行命令确认原生 Rust 动态库已正确加载：

```bash
python -c "import crystal_store; print(crystal_store.__version__, crystal_store.native_version())"
# 预期输出: 0.5.0 0.5.0
```

> **关于 NumPy**：`crystal-store` 不依赖 NumPy；如果你环境里已经装了 NumPy，传入连续的 `numpy.ndarray(dtype=np.float32)` 时底层会自动走零拷贝指针直传，不经过 Python list 转换。

---

## 方式二：免装环境，直接下载单文件 CLI（Windows `1.31 MB`）

前往 [GitHub Releases](https://github.com/xinruixinxi/crystal-store/releases/latest) 下载 `crystal-v0.5.0-x86_64-pc-windows-msvc.exe`（可重命名为 `crystal.exe`）。

不需要准备任何测试数据，两条命令就能在你本机跑通全栈基准（包括 LSM、788B 路由器、XChaCha20、1-bit 篡改拦截、密码学销毁、HDC、RaBitQ 磁盘密文重排与 ColPali MaxSim）：

```bash
# 1) 2 万文档加密写入 + 路由器冷启动 + XChaCha20 + 销毁 + HDC
./crystal.exe bench --docs 20000 --encrypted

# 2) 1 万条 1024 维向量 RaBitQ 1b/4b + 零 FP16 内存磁盘密文重排 + 2% 过滤 + ColPali MaxSim
./crystal.exe ann bench --vecs 10000 --dims 1024 --queries 50 --encrypted
```

下面是本机实跑 `pip install` 与 `crystal bench --docs 20000 --encrypted` 的真实终端截屏：

![pip install 与全栈加密基准实跑截图](images/01_pip_install_and_bench.png)

---

## 方式三：从源码编译 CLI / 原生动态库（Linux / macOS / Windows 通用）

需要 Rust `1.85+`。由于 `Cargo.lock` 零外部依赖，**完全离线也能编译**，不需要访问 crates.io：

```bash
git clone https://github.com/xinruixinxi/crystal-store.git
cd crystal-store

# 1. 编译命令行工具 (产物在 target/release/crystal)
cargo build --release --bin crystal

# 2. 如果你要给 C / Go / C# / Node 做跨语言 FFI，编译原生共享库:
cargo build --release --manifest-path bindings/python/native/Cargo.toml
# Windows: bindings/python/native/target/release/crystal_store_ffi.dll (~1.0 MB)
# Linux  : bindings/python/native/target/release/libcrystal_store_ffi.so
# macOS  : bindings/python/native/target/release/libcrystal_store_ffi.dylib

# 3. 跑全套单元测试（含 RFC 8439 / RFC 5869 / XChaCha20 官方测试向量）
cargo test --workspace
```

---

## 用 CLI 跑通一个完整的加密知识库流程

下面这 5 条命令会直接把当前仓库的 `crates/` 目录当作语料建库、加密落盘、写入一条私有覆盖记录、做混合检索并做全栈密码学校验：

```bash
# 1. 扫描目录建库（--key-file 若不存在会自动生成 32 字节随机主密钥）
./target/release/crystal db ingest --dir ./demo_db --src ./crates --key-file ./master.key

# 2. 写入一条私有加密记录，并指定屏蔽公域 doc:1
./target/release/crystal db add --dir ./demo_db \
  --cat "security/policy" \
  --title "密钥轮换规范" \
  --body "所有生产主密钥每 90 天经 KMS 轮换，旧文件必须执行密码学销毁。" \
  --override "doc:1" \
  --key-file ./master.key

# 3. 如有外部模型导出的向量（.jsonl 或 .fvecs），直接挂载为磁盘密文重排 ANN
# ./target/release/crystal db attach-vecs --dir ./demo_db --in ./embeddings.jsonl --bits 4 --key-file ./master.key

# 4. 混合检索 & 全库 CRC32C / Poly1305 完整性校验
./target/release/crystal db search --dir ./demo_db --q "XChaCha20 密钥轮换" --top 5 --key-file ./master.key
./target/release/crystal db verify --dir ./demo_db --key-file ./master.key
```

下一步：
- Python 开发者直接看 [Python 实战：本地 RAG 与私有覆盖](Python-RAG-Cookbook)
- 关心安全与加密细节的看 [安全实战：零明文、防篡改与 1 秒销毁](Vault-Crypto-Shred)
- 需要用 C / Go / C# / Node / Java 调用的看 [多语言调用指南](Multi-Language-FFI)
