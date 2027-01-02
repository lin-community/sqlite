# sqlite

English | [简体中文](README.zh-CN.md)

SQLite3 FFI bindings for [Lin](https://github.com/linlang-dev/lin) (`>=0.22.0`) built on `core.ffi`, [`lin-community/dynload`](https://github.com/lin-community/dynload) (`>=0.1.5`), and `core.alloc` runtime dynamic loading (`LoadLibraryA` on Windows, `dlopen` on Linux/macOS/Unix).

## Features

- **Zero C toolchain required**: Dynamically loads the system SQLite3 shared library at runtime via `dynload` and `core.ffi` (`CFunc`, `CVoid`), with `std.ffi` string/bytes helpers. Automatically calls `sqlite3_initialize()` for compatibility with `SQLITE_OMIT_AUTOINIT` builds (such as Windows Python / AWS CLI).
- **Database lifecycle**: `Database.Open`, `Database.OpenMemory` (`:memory:`), `Database.OpenWithFlags` (`OPEN_READONLY`, `OPEN_READWRITE`, `OPEN_CREATE`, `OPEN_URI`, `OPEN_MEMORY`, etc.), `Database.OpenWithLibrary`, `Close`, `SetBusyTimeout`, `Changes`, `LastInsertRowId`.
- **Direct & parameterized execution**: `Exec`, `Execute`, `Query`, `QueryOne`.
- **Prepared statements**: `Prepare`, `BindNull`, `BindInt`, `BindI64`, `BindF64`, `BindText`, `BindBlob`, `BindValue`, `BindAll`, `BindNamed`, `Step`, `Reset`, `ClearBindings`, `Finalize`.
- **Column access**: `ColumnCount`, `ColumnType`, `ColumnName`, `ColumnIsNull`, `ColumnInt`, `ColumnI64`, `ColumnF64`, `ColumnText`, `ColumnBlob`, `ColumnValue`, `ReadRow`.
- **Transactions**: `Begin`, `BeginWith(.Deferred | .Immediate | .Exclusive)`, `Commit`, `Rollback`, `InTransaction`, `db.WithTransaction(...)`, and generic `Transaction[T](db, ...)`.
- **Structured errors**: `SqliteError` captures primary/extended SQLite result codes, `sqlite3_errmsg` text, and SQL context (`IsConstraint()`, `IsBusy()`, `IsLibraryMissing()`).

## Installing SQLite3 Shared Library

This package loads the native SQLite3 shared library at runtime. If your system does not already have it on the default library search path, install it as follows (or point `LIN_SQLITE_LIB` to an explicit path):

### Windows (`sqlite3.dll`)

1. **Official precompiled DLL**: Download **Precompiled Binaries for Windows** (`sqlite-dll-win-x64-*.zip`) from [https://www.sqlite.org/download.html](https://www.sqlite.org/download.html), extract `sqlite3.dll`, and place it in a directory on your `PATH` (or alongside your executable).
2. **Package managers**:
   - **Scoop**: `scoop install sqlite`
   - **Winget**: `winget install SQLite.SQLite`
   - **Chocolatey**: `choco install sqlite`
   - **vcpkg**: `vcpkg install sqlite3:x64-windows`
3. **Existing tools**: If you have Python (`<PythonDir>\DLLs\sqlite3.dll`) or AWS CLI v2 (`C:\Program Files\Amazon\AWSCLIV2\sqlite3.dll`) installed, you can also set:
   ```powershell
   $env:LIN_SQLITE_LIB = "C:\path\to\sqlite3.dll"
   ```

### Linux (`libsqlite3.so.0` / `libsqlite3.so`)

- **Debian / Ubuntu**: `sudo apt-get update && sudo apt-get install -y libsqlite3-0`
- **Fedora / RHEL / CentOS**: `sudo dnf install -y sqlite-libs`
- **Arch Linux**: `sudo pacman -S sqlite`
- **Alpine Linux**: `apk add sqlite-libs`

### macOS (`libsqlite3.dylib`)

- macOS ships `/usr/lib/libsqlite3.dylib` out of the box (auto-detected).
- To use a newer Homebrew SQLite build:
  ```bash
  brew install sqlite
  export LIN_SQLITE_LIB="$(brew --prefix sqlite)/lib/libsqlite3.dylib"
  ```

### Custom Library Path

You can override library discovery at runtime via:
- Environment variable: `LIN_SQLITE_LIB=/path/to/libsqlite3.so`
- API: `sqlite.LoadLibraryFrom("/path/to/sqlite3.dll")` or `sqlite.Database.OpenWithLibrary(path, flags, libPath)`

## Quick Start

Requires Lin `>=0.22.0`. Add to `lin.toml`:

```toml
[dependencies]
"lin-community/sqlite" = "^0.1.7"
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

## Transactions & Loader

`Transaction[T]` and `Database.WithTransaction` roll back automatically if `COMMIT` fails (for example deferred foreign-key or busy errors), leaving the connection outside any open transaction. `LoadApi` tries all candidate libraries when an opened library lacks required SQLite symbols and lazy default loading is synchronized. `LoadLibraryFrom` installs a fresh handle and retires (never `dlclose`s) the previous one so existing databases stay callable. Strings passed to the C ABI (SQL, paths, parameter names) with an interior NUL byte are rejected with structured errors instead of being truncated.

## Development & Testing

```bash
lin fmt --check .
lin check --deny-warnings .
lin test -v .
```

- Offline unit tests (error codes, value/row mapping, library path resolution) always run without requiring an external SQLite3 library.
- End-to-end SQLite3 tests automatically run whenever a SQLite3 shared library is available on the host (or via `LIN_SQLITE_LIB`).
- Includes a headless `@Bench` suite in `src/sqlite_bench_test.lin`.

## License

[Apache-2.0](LICENSE)
