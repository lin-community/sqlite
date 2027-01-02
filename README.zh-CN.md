# sqlite

[English](README.md) | 简体中文

基于 `core.ffi`、[`lin-community/dynload`](https://github.com/lin-community/dynload)（`>=0.1.5`）与 `core.alloc` 运行时动态加载的 [Lin](https://github.com/linlang-dev/lin)（`>=0.22.0`）SQLite3 绑定库（Windows 使用 `LoadLibraryA`，Linux/macOS/Unix 使用 `dlopen`）。

## 特性

- **零 C 工具链依赖**：运行时通过 `dynload` 与 `core.ffi`（`CFunc`、`CVoid`）及 `std.ffi` 字符串/字节辅助函数动态加载系统 SQLite3 动态库；自动调用 `sqlite3_initialize()` 以兼容 `SQLITE_OMIT_AUTOINIT` 构建（如 Windows Python / AWS CLI 自带库）。
- **数据库生命周期**：`Database.Open`、`Database.OpenMemory`（`:memory:`）、`Database.OpenWithFlags`（`OPEN_READONLY`、`OPEN_READWRITE`、`OPEN_CREATE`、`OPEN_URI`、`OPEN_MEMORY` 等）、`Database.OpenWithLibrary`、`Close`、`SetBusyTimeout`、`Changes`、`LastInsertRowId`。
- **直接执行与参数化查询**：`Exec`、`Execute`、`Query`、`QueryOne`。
- **预处理语句**：`Prepare`、`BindNull`、`BindInt`、`BindI64`、`BindF64`、`BindText`、`BindBlob`、`BindValue`、`BindAll`、`BindNamed`、`Step`、`Reset`、`ClearBindings`、`Finalize`。
- **列值读取**：`ColumnCount`、`ColumnType`、`ColumnName`、`ColumnIsNull`、`ColumnInt`、`ColumnI64`、`ColumnF64`、`ColumnText`、`ColumnBlob`、`ColumnValue`、`ReadRow`。
- **事务控制**：`Begin`、`BeginWith(.Deferred | .Immediate | .Exclusive)`、`Commit`、`Rollback`、`InTransaction`、`db.WithTransaction(...)` 以及泛型辅助函数 `Transaction[T](db, ...)`。
- **结构化错误**：`SqliteError` 保留 SQLite 主/扩展结果码、`sqlite3_errmsg` 文本与 SQL 上下文（`IsConstraint()`、`IsBusy()`、`IsLibraryMissing()`）。

## 安装 SQLite3 动态库

本库在运行时动态加载系统的 SQLite3 动态库。若系统默认路径中尚未安装，请按以下方式获取（或通过环境变量 `LIN_SQLITE_LIB` 指定动态库绝对路径）：

### Windows (`sqlite3.dll`)

1. **官方预编译版**：从 [https://www.sqlite.org/download.html](https://www.sqlite.org/download.html) 下载 **Precompiled Binaries for Windows**（`sqlite-dll-win-x64-*.zip`），解压 `sqlite3.dll` 并放入 `PATH` 目录或可执行文件同级目录。
2. **包管理器**：
   - **Scoop**：`scoop install sqlite`
   - **Winget**：`winget install SQLite.SQLite`
   - **Chocolatey**：`choco install sqlite`
   - **vcpkg**：`vcpkg install sqlite3:x64-windows`
3. **已有工具自带**：若已安装 Python（`<PythonDir>\DLLs\sqlite3.dll`）或 AWS CLI v2（`C:\Program Files\Amazon\AWSCLIV2\sqlite3.dll`），也可设置：
   ```powershell
   $env:LIN_SQLITE_LIB = "C:\path\to\sqlite3.dll"
   ```

### Linux (`libsqlite3.so.0` / `libsqlite3.so`)

- **Debian / Ubuntu**：`sudo apt-get update && sudo apt-get install -y libsqlite3-0`
- **Fedora / RHEL / CentOS**：`sudo dnf install -y sqlite-libs`
- **Arch Linux**：`sudo pacman -S sqlite`
- **Alpine Linux**：`apk add sqlite-libs`

### macOS (`libsqlite3.dylib`)

- macOS 默认内置 `/usr/lib/libsqlite3.dylib`（自动探测）。
- 如需使用新版 Homebrew SQLite：
  ```bash
  brew install sqlite
  export LIN_SQLITE_LIB="$(brew --prefix sqlite)/lib/libsqlite3.dylib"
  ```

### 自定义动态库路径

可通过以下方式覆盖动态库发现逻辑：
- 环境变量：`LIN_SQLITE_LIB=/path/to/libsqlite3.so`
- API：`sqlite.LoadLibraryFrom("/path/to/sqlite3.dll")` 或 `sqlite.Database.OpenWithLibrary(path, flags, libPath)`

## 快速上手

要求 Lin `>=0.22.0`。在 `lin.toml` 中添加：

```toml
[dependencies]
"lin-community/sqlite" = "^0.1.7"
```

示例：

```lin
import sqlite

fun Main() -> Unit ! sqlite.SqliteError {
	let db = try sqlite.Database.OpenMemory()
	defer { _ = db.Close() }

	try db.Exec("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT NOT NULL, age INTEGER);")
	_ = try db.Execute("INSERT INTO users (name, age) VALUES (?, ?)", [.Text("Alice"), .Integer(30)])

	// 事务辅助函数（.Ok 自动提交，.Err 自动回滚）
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

## 事务与加载器

若 `COMMIT` 失败（例如延迟外键约束或数据库繁忙），`Transaction[T]` 与 `Database.WithTransaction` 会自动回滚，使连接回到无活动事务状态。`LoadApi` 在某个候选库缺少必需符号时会继续尝试其余候选库，并保证默认懒加载的并发安全；`LoadLibraryFrom` 安装新句柄并退休（不 `dlclose`）旧句柄，确保已打开连接仍可继续调用。传入 C ABI 的字符串（SQL、路径、参数名）若含内嵌 NUL 字节会被结构化错误拒绝，不会静默截断。

## 开发与测试

```bash
lin fmt --check .
lin check --deny-warnings .
lin test -v .
```

- 离线单元测试（错误码、值/行映射、库路径解析）无需外部 SQLite3 动态库即可运行。
- 当宿主机存在 SQLite3 动态库（或设置 `LIN_SQLITE_LIB`）时，会自动运行端到端 SQLite3 测试。
- `src/sqlite_bench_test.lin` 提供无头 `@Bench` 基准套件。

## 许可证

[Apache-2.0](LICENSE)
