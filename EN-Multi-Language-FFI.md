> [简体中文版](Multi-Language-FFI) | **English**

# Multi-Language Integration (C / C++ / Go / C# / Node.js / Java)

CrystalStore provides first-class packaged libraries for **Python** (`pip install crystal-store`) and **Rust** (`crystal-db` / `crystal-ann` / `crystal-vault`).

For **C, C++, Go, C# (.NET), Node.js/TypeScript, and Java**, we ship a panic-safe, zero-dependency C-ABI shared library (`crystal_store_ffi`) plus an official C99 header [`crystal_store.h`](https://github.com/xinruixinxi/crystal-store/blob/main/bindings/python/native/include/crystal_store.h) — or you can invoke the `1.31 MB` single-binary CLI directly with zero FFI setup.

## Build the Native Shared Library (0 External Crates)

```bash
cargo build --release --manifest-path bindings/python/native/Cargo.toml
# Windows: bindings/python/native/target/release/crystal_store_ffi.dll
# Linux  : bindings/python/native/target/release/libcrystal_store_ffi.so
# macOS  : bindings/python/native/target/release/libcrystal_store_ffi.dylib
```

*(Tip: if you installed `crystal-store` via `pip`, the prebuilt shared library for your OS/arch is already inside `site-packages/crystal_store/_native/`.)*

### FFI Rules
1. Free every owned `char *` JSON return value with `crystal_string_free(ptr)`.
2. Never free `crystal_version()` or `crystal_last_error()`.
3. Check `NULL` / `-1` returns and call `crystal_last_error()` on the same thread for UTF-8 error details.

---

## Verified Live Execution (C# .NET 10 + Node.js v24 + Java 17)

![Verified C#, Node.js, and Java live outputs](images/05_multilang_csharp_node_java.png)

---

## C / C++

```c
#include <stdio.h>
#include "crystal_store.h"

int main(void) {
    printf("version: %s\n", crystal_version());
    CrystalVaultHandle *v = crystal_vault_open("./c_vaults", "demo");
    if (!v) { fprintf(stderr, "%s\n", crystal_last_error()); return 1; }

    crystal_vault_insert(v, "ops/sec", "Key Policy", "Rotate every 90 days.", "sec", NULL);
    char *hits = crystal_vault_search(v, "Rotate", NULL, 5);
    if (hits) { printf("%s\n", hits); crystal_string_free(hits); }

    char *receipt = crystal_vault_crypto_shred(v);
    if (receipt) { printf("%s\n", receipt); crystal_string_free(receipt); }
    crystal_vault_close(v);
    return 0;
}
```

## C# / .NET (`[DllImport]` P/Invoke)

```csharp
using System.Runtime.InteropServices;

internal static class CrystalNative {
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
}
```

## Go (`cgo`)

```go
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

func main() {
    dir, ns, key := C.CString("./go_db"), C.CString("svc"), C.CString("./master.key")
    defer C.free(unsafe.Pointer(dir))
    defer C.free(unsafe.Pointer(ns))
    defer C.free(unsafe.Pointer(key))

    db := C.crystal_db_open(dir, ns, key, 1) // 1 = Zero-FP16-RAM disk rerank
    if db == nil { panic(C.GoString(C.crystal_last_error())) }
    defer C.crystal_db_close(db)

    q := C.CString("XChaCha20")
    defer C.free(unsafe.Pointer(q))
    res := C.crystal_db_query(db, q, nil, 0, nil, 5, 64, 4, 60.0)
    if res != nil {
        defer C.crystal_string_free(res)
        fmt.Println(C.GoString(res))
    }
}
```

## Node.js / TypeScript & Java

- **Low-frequency / zero-dependency**: spawn the `1.31 MB` single-binary `crystal` CLI via `child_process.execFileSync` (Node.js) or `ProcessBuilder` (Java) — verified in the screenshot above.
- **High-frequency in-process**: load `crystal_store_ffi` directly with `koffi` / `bun:ffi` (Node/Bun) or JDK 22+ `java.lang.foreign` FFM API using [`crystal_store.h`](https://github.com/xinruixinxi/crystal-store/blob/main/bindings/python/native/include/crystal_store.h).
