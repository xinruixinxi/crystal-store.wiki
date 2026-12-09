# 安全实战：磁盘零明文、1-Bit 篡改拦截与 1 秒密码学销毁

很多本地知识库工具口头上说“数据留在本地很安全”，但打开磁盘一看全是明文 SQLite、JSON 或纯文本向量文件——一旦电脑借出、备份泄露或磁盘被镜像，所有隐私直接裸奔。

CrystalStore 从最底层 `crystal-vault` 起统一使用 **`SCRYP002`** 可寻址分块认证加密容器：
- **算法**：纯 Rust 实现 `XChaCha20-Poly1305`（192-bit 扩展随机 Nonce）+ `HKDF-SHA256`（按命名空间派生独立子密钥），全部已通过 RFC 8439、RFC 5869 与 `draft-irtf-cfrg-xchacha` 官方测试向量。
- **分块可寻址**：每 64 KiB 明文独立生成随机 Nonce + 16 字节 Poly1305 认证标签，读取文件中间某一条记录时**无需解密整个文件**。
- **防篡改**：头部魔数、元数据与每个密文块都受 AEAD 认证保护，哪怕磁盘坏道或攻击者改坏 **1 个比特**，校验与读取都会直接报错中止。
- **密码学销毁（Crypto-Shredding）**：覆写命名空间随机盐值与密文内容，即使旧磁盘块尚未被 SSD GC 擦除，也没有任何办法再推导出解密密钥，同时签发 64 位十六进制 `SHA-256` 销毁回执。

---

## 1. 完整验证脚本（验证零明文 + 1-Bit 篡改拦截 + 销毁回执）

你可以直接跑下面这段代码，亲眼确认三件事：
1. 落盘文件 `vault.scryp` 头部是 `53 43 52 59 50 30 30 32`（`SCRYP002`），全文搜不到任何写入的明文关键词；
2. `crypto_shred()` 在几毫秒内完成销毁并给出 `receipt_sha256`；
3. 对加密后的 `.cvec.scryp` 向量文件人为翻转 1 个比特（`^= 0x01`），`verify_file()` 当场抛出 `CrystalStoreError`。

```python
import math
import os
import tempfile
import time
from pathlib import Path
from crystal_store import CrystalAnn, CrystalStoreError, CrystalVault


def unit_vec(seed: int, dims: int = 128):
    s = (seed * 6364136223846793005 + 1442695040888963407) & ((1 << 64) - 1)
    vals = []
    for _ in range(dims):
        s = (s * 6364136223846793005 + 1442695040888963407) & ((1 << 64) - 1)
        vals.append(((s >> 33) / float(1 << 31)) * 2.0 - 1.0)
    norm = math.sqrt(sum(v * v for v in vals)) or 1.0
    return [v / norm for v in vals]


with tempfile.TemporaryDirectory() as tmp:
    vault_dir = Path(tmp) / "vaults"
    with CrystalVault.open(vault_dir, namespace="legal_2026") as v:
        did = v.insert(
            "contracts/nda",
            "核心客户保密协议-2026Q2",
            "违约金条款 SECRET_CLAUSE_900W，密钥每 90 天经外部 KMS 轮换。",
            tags=["nda", "confidential"],
        )
        ver = v.verify()
        print(f"[1] 已加密落盘 Vault: doc_id={did} | chunks={ver.chunk_count} | disk={ver.disk_bytes} B")

        # 直接读取底层磁盘原始字节，检查是否存在明文泄露
        scryp_file = next(vault_dir.rglob("*.scryp"))
        raw = scryp_file.read_bytes()
        leak = (b"SECRET_CLAUSE_900W" in raw) or ("违约金".encode("utf-8") in raw)
        hex_preview = " ".join(f"{b:02x}" for b in raw[:24])
        print(f"[2] 磁盘文件检查: {scryp_file.name} ({len(raw)} B)")
        print(f"    头部 24 字节 : {hex_preview}")
        print(f"    容器魔数     : {raw[:8]!r} | 磁盘检索明文关键词命中 = {leak}")

        t0 = time.perf_counter()
        receipt = v.crypto_shred()
        print(f"[3] 1 秒密码学销毁完成 ({(time.perf_counter() - t0) * 1000:.2f} ms):")
        print(f"    purged_records = {receipt.purged_records}")
        print(f"    receipt_sha256 = {receipt.receipt_sha256}")

    # 演示对加密向量文件翻转 1 个比特后被 Poly1305 当场拦截
    ann_path = Path(tmp) / "sensitive.cvec.scryp"
    key_path = Path(tmp) / "ann.key"
    key_path.write_bytes(os.urandom(32))
    vecs = [(i + 1, unit_vec(200 + i, 128)) for i in range(32)]
    with CrystalAnn.build(vecs, bits=4) as idx:
        idx.save(ann_path, key_file=key_path, namespace="legal_ann")
    print(f"\n[4] 篡改前校验 .cvec.scryp: OK ({CrystalAnn.verify_file(ann_path, key_file=key_path, namespace='legal_ann')} vectors verified)")

    buf = bytearray(ann_path.read_bytes())
    flip_pos = len(buf) // 2
    buf[flip_pos] ^= 0x01
    ann_path.write_bytes(bytes(buf))
    print(f"[5] 人为翻转磁盘密文偏移 0x{flip_pos:X} 的 1 个比特后重新校验...")
    try:
        CrystalAnn.verify_file(ann_path, key_file=key_path, namespace="legal_ann")
    except CrystalStoreError as err:
        print(f"    [BLOCKED] Poly1305 AEAD 当场拦截: {err}")
```

### 真实运行结果截图

![SCRYP002 磁盘零明文、1-bit 篡改拦截与销毁回执实跑截图](images/03_vault_hex_tamper_shred.png)

---

## 2. 生产部署时的密钥管理建议

1. **主密钥与数据目录物理分离**：`CrystalDb.open(db_dir, key_file=...)` 允许把 `master.key` 放在数据目录之外（比如受限权限目录 `/etc/crystal/master.key`、`chmod 600`），避免打包备份数据目录时把密钥一并传出去。
2. **主密钥丢失无法找回**：CrystalStore 没有后门、没有云端托管。如果 `master.key` 或 Vault 命名空间 `.salt` 丢失，密文在密码学上不可恢复——请务必在生产前做好密钥离线备份。
3. **关于第三方安全审计**：当前纯 Rust 密码学实现已通过全部 RFC 官方测试向量，但**尚未进行第三方独立安全机构的外部密码学审计**。如果你的行业受强监管（如金融核心/政务密评），请先查阅主仓 [SECURITY.md](https://github.com/xinruixinxi/crystal-store/blob/main/SECURITY.md) 或通过 `AeadCipher` / `KeyProvider` SPI 替换为贵司合规的 HSM / KMS / OpenSSL / SM4 实现。
