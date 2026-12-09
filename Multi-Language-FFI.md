> **简体中文** | [English Version](EN-Multi-Language-FFI)

# 多语言调用指南（C / C++ / Go / C# / Node.js / Java）

先说清楚当前各语言的真实支持方式，绝不虚构尚未发布的包名：

| 语言 | 当前推荐接入方式 | 说明 |
| :--- | :--- | :--- |
| **Python** | `pip install crystal-store`（官方 PyPI） | 一等支持，预编译 4 平台 Wheel（`473–537 KiB`），0 运行时依赖。 |
| **Rust** | 直接依赖 `crystal-db` / `crystal-ann` / `crystal-vault` | 一等原生支持，见 [Rust 原生嵌入与 SPI 扩展](Rust-Embedding-and-SPI)。 |
| **C / C++** | 链接原生共享库 `crystal_store_ffi` + [`crystal_store.h`](https://github.com/xinruixinxi/crystal-store/blob/main/bindings/python/native/include/crystal_store.h) | 零依赖纯 Rust C-ABI（29 个导出函数，panic 隔离）。 |
| **Go** | `cgo` 引用 `crystal_store.h` 链接 `libcrystal_store_ffi` | 直接调 C-ABI，或零 cgo 场景调用 `crystal` CLI。 |
| **C# / .NET** | `[DllImport("crystal_store_ffi")]` P/Invoke | **本机 .NET 10 实跑通过**（见下方代码与截图）。 |
| **Node.js / TypeScript** | `koffi` / `bun:ffi` 调共享库，或零依赖 `child_process` 调 `crystal` CLI | **本机 Node.js v24 实跑通过**（见下方截图）。 |
| **Java / Kotlin** | `ProcessBuilder` 调 `crystal` CLI，或 JDK 22+ `java.lang.foreign` / JNA 调共享库 | **本机 Java 17 实跑通过**（见下方截图）。 |

---

## 第一步：获取共享库 `crystal_store_ffi` 与头文件

两分钟离线编出本机动态库（依然是 0 外部 crate）：

```bash
git clone https://github.com/xinruixinxi/crystal-store.git
cd crystal-store
cargo build --release --manifest-path bindings/python/native/Cargo.toml
```

产物位置：
- **Windows**：`bindings/python/native/target/release/crystal_store_ffi.dll`（约 `1.01 MB`）
- **Linux**：`bindings/python/native/target/release/libcrystal_store_ffi.so`
- **macOS**：`bindings/python/native/target/release/libcrystal_store_ffi.dylib`
- **C 头文件**：[`bindings/python/native/include/crystal_store.h`](https://github.com/xinruixinxi/crystal-store/blob/main/bindings/python/native/include/crystal_store.h)

> **偷懒技巧**：如果你机器上装了 Python 的 `pip install crystal-store`，也可以直接从 `site-packages/crystal_store/_native/` 里把已经为当前平台编好的 `.dll` / `.so` / `.dylib` 拷出来给其他语言用。

### C-ABI 内存与错误约定（所有 FFI 语言通用）
1. 任何返回 `char *`（JSON 字符串）的函数，用完必须调用 `crystal_string_free(ptr)` 释放；
2. `crystal_version()` 和 `crystal_last_error()` 返回的是只读指针，**不要释放**；
3. 指针返回 `NULL` 或整数返回 `-1` 时，立刻在同一线程调用 `crystal_last_error()` 获取 UTF-8 错误信息；
4. 所有浮点向量参数均为行主序（row-major）连续 `float`（32-bit IEEE 754）数组指针。

---

## 实跑验证截图（C# .NET 10 + Node.js v24 + Java 17）

下面三组语言代码均已在本机真实编译执行：

![C# P/Invoke、Node.js v24、Java 17 真实运行截图](images/05_multilang_csharp_node_java.png)

---

## 1. C / C++（直接引用 `crystal_store.h`）

```c
#include <stdio.h>
#include <stdlib.h>
#include "crystal_store.h"

int main(void) {
    printf("CrystalStore C-ABI version: %s\n", crystal_version());

    CrystalVaultHandle *vault = crystal_vault_open("./c_vaults", "c_app");
    if (!vault) {
        fprintf(stderr, "open failed: %s\n", crystal_last_error());
        return 1;
    }

    int64_t doc_id = crystal_vault_insert(
        vault,
        "embedded/firmware",
        "OTA Signing Key Policy",
        "Verify Ed25519 signature before flashing; store audit log in SCRYP002.",
        "ota,security",
        NULL
    );
    if (doc_id < 0) {
        fprintf(stderr, "insert failed: %s\n", crystal_last_error());
        crystal_vault_close(vault);
        return 1;
    }
    printf("Inserted doc_id=%lld\n", (long long)doc_id);

    char *hits_json = crystal_vault_search(vault, "SCRYP002 audit", NULL, 5);
    if (hits_json) {
        printf("Search JSON: %s\n", hits_json);
        crystal_string_free(hits_json);
    }

    char *shred_json = crystal_vault_crypto_shred(vault);
    if (shred_json) {
        printf("Shred Receipt: %s\n", shred_json);
        crystal_string_free(shred_json);
    }

    crystal_vault_close(vault);
    return 0;
}
```

Linux / macOS 编译运行示例：

```bash
cc main.c \
  -I bindings/python/native/include \
  -L bindings/python/native/target/release \
  -lcrystal_store_ffi \
  -Wl,-rpath,'$ORIGIN/bindings/python/native/target/release' \
  -o crystal_c_demo
./crystal_c_demo
```

---

## 2. C# / .NET（`[DllImport]` P/Invoke，本机 .NET 10 实跑通过）

把 `crystal_store_ffi.dll`（Linux/macOS 为 `.so` / `.dylib`）放到输出目录，无需任何 NuGet 第三方包：

```csharp
using System.Runtime.InteropServices;

internal static class CrystalNative
{
    private const string Lib = "crystal_store_ffi";

    [DllImport(Lib, CallingConvention = CallingConvention.Cdecl)]
    public static extern IntPtr crystal_version();

    [DllImport(Lib, CallingConvention = CallingConvention.Cdecl)]
    public static extern void crystal_string_free(IntPtr ptr);

    [DllImport(Lib, CallingConvention = CallingConvention.Cdecl)]
    public static extern IntPtr crystal_vault_open(
        [MarshalAs(UnmanagedType.LPUTF8Str)] string rootDir,
        [MarshalAs(UnmanagedType.LPUTF8Str)] string ns);

    [DllImport(Lib, CallingConvention = CallingConvention.Cdecl)]
    public static extern void crystal_vault_close(IntPtr handle);

    [DllImport(Lib, CallingConvention = CallingConvention.Cdecl)]
    public static extern long crystal_vault_insert(
        IntPtr handle,
        [MarshalAs(UnmanagedType.LPUTF8Str)] string category,
        [MarshalAs(UnmanagedType.LPUTF8Str)] string title,
        [MarshalAs(UnmanagedType.LPUTF8Str)] string body,
        [MarshalAs(UnmanagedType.LPUTF8Str)] string? tagsCsv,
        [MarshalAs(UnmanagedType.LPUTF8Str)] string? overrideKey);

    [DllImport(Lib, CallingConvention = CallingConvention.Cdecl)]
    public static extern IntPtr crystal_vault_search(
        IntPtr handle,
        [MarshalAs(UnmanagedType.LPUTF8Str)] string query,
        [MarshalAs(UnmanagedType.LPUTF8Str)] string? categoryPrefix,
        nuint topK);

    [DllImport(Lib, CallingConvention = CallingConvention.Cdecl)]
    public static extern IntPtr crystal_vault_crypto_shred(IntPtr handle);

    public static string TakeJson(IntPtr ptr)
    {
        if (ptr == IntPtr.Zero) throw new InvalidOperationException("CrystalStore native error");
        try { return Marshal.PtrToStringUTF8(ptr) ?? ""; }
        finally { crystal_string_free(ptr); }
    }
}

class Program
{
    static void Main()
    {
        string ver = Marshal.PtrToStringUTF8(CrystalNative.crystal_version()) ?? "?";
        Console.WriteLine($"[C# .NET P/Invoke] crystal_store_ffi version = {ver}");

        string dir = Path.Combine(Path.GetTempPath(), "crystal_cs_demo");
        IntPtr vault = CrystalNative.crystal_vault_open(dir, "dotnet_team");
        try
        {
            long id = CrystalNative.crystal_vault_insert(
                vault, "erp/finance", "Q3 Audit Rule",
                "Zero plaintext on disk via SCRYP002 XChaCha20-Poly1305.",
                "finance,audit", null);
            Console.WriteLine($"[C#] Inserted encrypted record doc_id={id}");

            string hitsJson = CrystalNative.TakeJson(
                CrystalNative.crystal_vault_search(vault, "SCRYP002 XChaCha20", null, 5));
            Console.WriteLine($"[C#] Search JSON = {hitsJson}");

            string shredJson = CrystalNative.TakeJson(CrystalNative.crystal_vault_crypto_shred(vault));
            Console.WriteLine($"[C#] Shred Receipt = {shredJson}");
        }
        finally
        {
            CrystalNative.crystal_vault_close(vault);
        }
    }
}
```

---

## 3. Go（`cgo` 直接链接 `crystal_store.h`）

```go
package main

/*
#cgo CFLAGS: -I./bindings/python/native/include
#cgo LDFLAGS: -L./bindings/python/native/target/release -lcrystal_store_ffi
#include <stdlib.h>
#include "crystal_store.h"
*/
import "C"
import (
	"fmt"
	"unsafe"
)

func takeJSON(ptr *C.char) (string, error) {
	if ptr == nil {
		return "", fmt.Errorf("crystal error: %s", C.GoString(C.crystal_last_error()))
	}
	defer C.crystal_string_free(ptr)
	return C.GoString(ptr), nil
}

func main() {
	fmt.Println("version:", C.GoString(C.crystal_version()))

	cDir := C.CString("./go_db")
	cNs := C.CString("go_svc")
	cKey := C.CString("./master.key")
	defer C.free(unsafe.Pointer(cDir))
	defer C.free(unsafe.Pointer(cNs))
	defer C.free(unsafe.Pointer(cKey))

	db := C.crystal_db_open(cDir, cNs, cKey, 1) // 1 = Zero-FP16-RAM disk rerank
	if db == nil {
		panic(C.GoString(C.crystal_last_error()))
	}
	defer C.crystal_db_close(db)

	cCat := C.CString("backend/rpc")
	cTitle := C.CString("gRPC Deadline Policy")
	cBody := C.CString("Enforce 3s context.WithTimeout on all internal RPC calls.")
	defer C.free(unsafe.Pointer(cCat))
	defer C.free(unsafe.Pointer(cTitle))
	defer C.free(unsafe.Pointer(cBody))

	docID := C.crystal_db_upsert_private(db, cCat, cTitle, cBody, nil, nil)
	fmt.Println("inserted private doc_id:", int64(docID))

	cQuery := C.CString("gRPC Deadline timeout")
	defer C.free(unsafe.Pointer(cQuery))

	res, err := takeJSON(C.crystal_db_query(db, cQuery, nil, 0, nil, 5, 64, 4, 60.0))
	if err != nil {
		panic(err)
	}
	fmt.Println("query result:", res)
}
```

Linux 运行时记得带上 `LD_LIBRARY_PATH=./bindings/python/native/target/release go run .`（macOS 为 `DYLD_LIBRARY_PATH`）。

---

## 4. Node.js / TypeScript

### 方式 A：零 npm 依赖，直接调用 `crystal` CLI（本机 Node.js v24 实跑通过）

适合脚本、桌面 Electron 后端、CI 工具等中低频场景，不用配任何原生编译链：

```javascript
import { execFileSync } from "node:child_process";

const cli = "./crystal.exe"; // Linux / macOS 为 "./crystal"
const dir = "./node_vaults";

console.log(
  execFileSync(cli, [
    "vault", "add", "--dir", dir, "--ns", "node_app",
    "--cat", "api/auth", "--title", "JWT Refresh Policy",
    "--body", "Rotate refresh tokens on every use; store zero plaintext on disk.",
    "--tags", "auth,jwt",
  ], { encoding: "utf8" }).trim()
);

console.log(
  execFileSync(cli, [
    "vault", "search", "--dir", dir, "--ns", "node_app",
    "--q", "refresh tokens", "--top", "3",
  ], { encoding: "utf8" }).trim()
);
```

### 方式 B：高频进程内直调（`koffi` 或 `bun:ffi`）

如果需要在 Node/Bun 服务进程里以亚毫秒延迟高频检索，用 `koffi` 直接加载动态库（无 node-gyp 编译）：

```typescript
import koffi from "koffi";

const lib = koffi.load("./crystal_store_ffi.dll"); // Linux: ./libcrystal_store_ffi.so
const crystal_version = lib.func("const char *crystal_version()");
const crystal_string_free = lib.func("void crystal_string_free(void *ptr)");
const crystal_vault_open = lib.func("void *crystal_vault_open(const char *dir, const char *ns)");
const crystal_vault_close = lib.func("void crystal_vault_close(void *h)");
const crystal_vault_search = lib.func("void *crystal_vault_search(void *h, const char *q, const char *cat, size_t top_k)");

console.log("native version:", crystal_version());
```

---

## 5. Java / Kotlin（本机 Java 17 实跑通过）

- **JDK 8–21 零依赖最简接入**：直接通过 `ProcessBuilder` 调用 `1.31 MB` 单文件 `crystal`（不引入 JNI/JNA 原生崩溃风险）：

```java
import java.nio.charset.StandardCharsets;
import java.nio.file.*;

public class CrystalJavaDemo {
    static String run(String... cmd) throws Exception {
        ProcessBuilder pb = new ProcessBuilder(cmd);
        pb.redirectErrorStream(true);
        Process p = pb.start();
        String out = new String(p.getInputStream().readAllBytes(), StandardCharsets.UTF_8);
        if (p.waitFor() != 0) throw new RuntimeException("CLI failed: " + out);
        return out.trim();
    }

    public static void main(String[] args) throws Exception {
        String cli = "./crystal.exe";
        Path dir = Files.createTempDirectory("crystal-java-");
        System.out.println(run(cli, "vault", "add", "--dir", dir.toString(), "--ns", "jvm_svc",
            "--cat", "payments/risk", "--title", "Fraud Rule v3",
            "--body", "Block velocity anomalies with SCRYP002 local audit vault.", "--tags", "risk,java"));
        System.out.println(run(cli, "vault", "search", "--dir", dir.toString(), "--ns", "jvm_svc",
            "--q", "velocity SCRYP002", "--top", "3"));
    }
}
```

- **JDK 22+ 进程内直调**：直接用官方内置的 `java.lang.foreign`（FFM API）按 [`crystal_store.h`](https://github.com/xinruixinxi/crystal-store/blob/main/bindings/python/native/include/crystal_store.h) 的函数签名绑定 `crystal_store_ffi` 即可，免 JNI 胶水代码。
