# sqlite

SQLite3 FFI bindings for [Lin](https://github.com/linlang-dev/lin) built on `core.ffi` + `std.ffi` runtime dynamic loading (`LoadLibraryA` on Windows, `dlopen` on Linux/macOS/Unix).

基于 `core.ffi` + `std.ffi` 运行时动态加载的 Lin 语言 SQLite3 绑定库（Windows 使用 `LoadLibraryA`，Linux/macOS/Unix 使用 `dlopen`）。

---

## Features / 特性

- **Zero C toolchain required / 零 C 工具链依赖**：Dynamically loads the system SQLite3 shared library at runtime via `core.ffi` (`CFunc`, `CVoid`) and `std.ffi` (`ToCString`, `StringFromC`, `StringFromBytes`). Automatically calls `sqlite3_initialize()` for compatibility with `SQLITE_OMIT_AUTOINIT` builds (such as Windows Python / AWS CLI).
- **Database lifecycle / 数据库管理**：`Database.Open`, `Database.OpenMemory` (`:memory:`), `Database.OpenWithFlags` (`OPEN_READONLY`, `OPEN_READWRITE`, `OPEN_CREATE`, `OPEN_URI`, `OPEN_MEMORY`, etc.), `Database.OpenWithLibrary`, `Close`, `SetBusyTimeout`, `Changes`, `LastInsertRowId`.
- **Direct & parameterized execution / 直接执行与参数化查询**：`Exec`, `Execute`, `Query`, `QueryOne`.
- **Prepared statements / 预处理语句**：`Prepare`, `BindNull`, `BindInt`, `BindI64`, `BindF64`, `BindText`, `BindBlob`, `BindValue`, `BindAll`, `BindNamed`, `Step`, `Reset`, `ClearBindings`, `Finalize`.
- **Column access / 列值读取**：`ColumnCount`, `ColumnType`, `ColumnName`, `ColumnIsNull`, `ColumnInt`, `ColumnI64`, `ColumnF64`, `ColumnText`, `ColumnBlob`, `ColumnValue`, `ReadRow`.
- **Transactions / 事务控制**：`Begin`, `BeginWith(.Deferred | .Immediate | .Exclusive)`, `Commit`, `Rollback`, `InTransaction`, `db.WithTransaction(...)`, and generic `Transaction[T](db, ...)`.
- **Structured errors / 结构化错误**：`SqliteError` captures primary/extended SQLite result codes, `sqlite3_errmsg` text, and SQL context (`IsConstraint()`, `IsBusy()`, `IsLibraryMissing()`).

---

## Installing SQLite3 Shared Library / 安装 SQLite3 动态库

This package loads the native SQLite3 shared library at runtime. If your system does not already have it on the default library search path, install it as follows (or point `LIN_SQLITE_LIB` to an explicit path):

本库在运行时动态加载系统的 SQLite3 动态库。若系统默认路径中尚未安装，请按以下方式获取（或通过环境变量 `LIN_SQLITE_LIB` 指定动态库绝对路径）：

### Windows (`sqlite3.dll`)

1. **Official precompiled DLL / 官方预编译版**：Download **Precompiled Binaries for Windows** (`sqlite-dll-win-x64-*.zip`) from [https://www.sqlite.org/download.html](https://www.sqlite.org/download.html), extract `sqlite3.dll`, and place it in a directory on your `PATH` (or alongside your executable).
2. **Package managers / 包管理器**：
   - **Scoop**：`scoop install sqlite`
   - **Winget**：`winget install SQLite.SQLite`
   - **Chocolatey**：`choco install sqlite`
   - **vcpkg**：`vcpkg install sqlite3:x64-windows`
3. **Existing tools / 已有工具自带**：If you have Python (`<PythonDir>\DLLs\sqlite3.dll`) or AWS CLI v2 (`C:\Program Files\Amazon\AWSCLIV2\sqlite3.dll`) installed, you can also set:
   ```powershell
   $env:LIN_SQLITE_LIB = "C:\path\to\sqlite3.dll"
   ```

### Linux (`libsqlite3.so.0` / `libsqlite3.so`)

- **Debian / Ubuntu**：
  ```bash
  sudo apt-get update && sudo apt-get install -y libsqlite3-0
  ```
- **Fedora / RHEL / CentOS**：
  ```bash
  sudo dnf install -y sqlite-libs
  ```
- **Arch Linux**：
  ```bash
  sudo pacman -S sqlite
  ```
- **Alpine Linux**：
  ```bash
  apk add sqlite-libs
  ```

### macOS (`libsqlite3.dylib`)

- macOS ships `/usr/lib/libsqlite3.dylib` out of the box (auto-detected).
- To use a newer Homebrew SQLite build / 如需使用新版 Homebrew SQLite：
  ```bash
  brew install sqlite
  export LIN_SQLITE_LIB="$(brew --prefix sqlite)/lib/libsqlite3.dylib"
  ```

### Custom Library Path / 自定义动态库路径

You can override library discovery at runtime via:
- Environment variable: `LIN_SQLITE_LIB=/path/to/libsqlite3.so`
- API: `sqlite.LoadLibraryFrom("/path/to/sqlite3.dll")` or `sqlite.Database.OpenWithLibrary(path, flags, libPath)`

---

## Quick Start / 快速上手

Add to `lin.toml`:

```toml
[dependencies]
"lin-community/sqlite" = "0.1.2"
```

Example:

```lin
import sqlite

fun Main() -> Unit ! sqlite.SqliteError {
	let db = try sqlite.Database.OpenMemory()
	defer { _ = db.Close() }

	try db.Exec("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT NOT NULL, age INTEGER);")
	_ = try db.Execute("INSERT INTO users (name, age) VALUES (?, ?)", [.Text("Alice"), .Integer(30)])

	// Transaction helper (auto-commits on .Ok, auto-rolls back on .Err)
	_ = try sqlite.Transaction[I64](db, (tx) => {
		tx.Execute("INSERT INTO users (name, age) VALUES (?, ?)", [.Text("Bob"), .Integer(25)])
	})

	let rows = try db.Query("SELECT id, name, age FROM users ORDER BY id", [])
	var i: I64 = 0
	for i < rows.Len() {
		let row = rows[i]
		Println(row.GetText(1).UnwrapOr("") + ": " + I64ToString(row.GetInt(2).UnwrapOr(0)))
		i += 1
	}
	.Ok(.())
}
```

---

## Transactions & Loader / 事务与加载器

`Transaction[T]` and `Database.WithTransaction` roll back automatically if `COMMIT` fails (for example deferred foreign-key or busy errors), leaving the connection outside any open transaction. `LoadApi` tries all candidate libraries when an opened library lacks required SQLite symbols and lazy default loading is synchronized. `LoadLibraryFrom` installs a fresh handle and retires (never `dlclose`s) the previous one so existing databases stay callable. Strings passed to the C ABI (SQL, paths, parameter names) with an interior NUL byte are rejected with structured errors instead of being truncated.

## Development & Testing / 开发与测试

```bash
lin fmt --check .
lin check --deny-warnings .
lin test -v .
```

- Offline unit tests (error codes, value/row mapping, library path resolution) always run without requiring an external SQLite3 library.
- End-to-end SQLite3 tests automatically run whenever a SQLite3 shared library is available on the host (or via `LIN_SQLITE_LIB`).

## License

[Apache-2.0](LICENSE)
