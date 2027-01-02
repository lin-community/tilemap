# tilemap

[English](README.md) | 简体中文

纯 Lin、与渲染器无关的正交 [Tiled](https://www.mapeditor.org/) JSON 与 `.tmx` XML 瓦片地图解析、碰撞/对象查询与视口裁剪库。

- **纯 Lin 且跨平台可移植**：不导入 `std.net`、`std.fs`、`std.time` 或 `std.ffi`，可直编原生目标、`wasm32` 与 `js`；仅依赖纯 Lin `lin-community/gzip`（`>=0.3.1`）用于 `.tmx` 图层 zlib/gzip 解压。
- **严格校验与流式零 DOM 解析（`0 unsafe`）**：严格执行 RFC 8259 JSON 规范（禁止重复键、可配置 `maxJsonDepth`、严格转义与数字校验），直接将图块数组流式写入 `List[I64]` 并在分配前完成 `TilemapLimits` 与防溢出校验。
- **渲染器无关**：提供扁平数组图块层、GID 翻转标志辅助函数、碰撞判定、按名预索引的对象查询、世界↔瓦片坐标互转以及钳制到地图边界的半开区间 `VisibleRange` 视口裁剪。

## 安装

在 `lin.toml` 中添加依赖（需要 [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`）：

```toml
[dependencies]
"lin-community/tilemap" = "0.1.7"
```

## 快速开始

```lin
import tilemap

fun Demo(jsonSrc: String) {
	let tm = match tilemap.TileMap.Parse(jsonSrc) {
		.Ok(m) => m
		.Err(e) => {
			panic "tilemap parse failed: " + e.ToString()
		}
	}

	let rawGid = tm.TileAt("ground", 2, 0)
	let tileId = tilemap.StripGidFlags(rawGid)
	let flippedH = tilemap.IsFlippedH(rawGid)
	let blocked = tm.IsSolid(0, 0)

	let spawns = tm.ObjectsNamed("player")
	let tile = tm.WorldToTile(-8.0, 32.0)
	let world = tm.TileToWorld(tile.tx, tile.ty)

	// 半开区间 [minTx, maxTx) x [minTy, maxTy)，自动钳制至 [0, width) x [0, height)
	let view = tm.VisibleRange(-16.0, 0.0, 320.0, 240.0)
	var ty = view.minTy
	for ty < view.maxTy {
		var tx = view.minTx
		for tx < view.maxTx {
			_ = tm.TileAt("ground", tx, ty)
			tx += 1
		}
		ty += 1
	}

	_ = tileId
	_ = flippedH
	_ = blocked
	_ = spawns
	_ = world
}
```

## 核心 API

| 符号 | 说明 |
| :--- | :--- |
| `TilemapErrorKind` | 错误分类枚举：`BadJson`、`BadMap`、`LimitExceeded` |
| `TilemapError` | 结构化错误，含 `kind: TilemapErrorKind`、`message: String` 与 `ToString()` |
| `TilemapLimits` | 分配前安全上限（`maxWidth=4096`、`maxHeight=4096`、`maxLayers=64`、`maxObjects=65536`、`maxTiles=16777216`、`maxInputBytes=33554432`、`maxJsonDepth=128`） |
| `TileRect` | 半开瓦片矩形 `[minTx, maxTx) x [minTy, maxTy)`，含 `IsEmpty()`、`Width()`、`Height()` |
| `TileCoord` / `WorldPos` | 整数瓦片坐标 `(tx, ty)` 与连续世界坐标 `(x, y)` |
| `TileLayer` / `MapObject` / `TilesetRef` | 图块层、对象层实体与图块集元数据 |
| `PropertyValue` | 自定义属性枚举：`BoolVal`、`IntVal`、`FloatVal`、`StrVal` |
| `TileMap.Parse(src)` | 使用 `TilemapLimits.Default()` 解析正交 Tiled JSON |
| `TileMap.ParseWithLimits(src, limits)` | 使用自定义安全预算解析正交 Tiled JSON |
| `TileMap.ParseTmx(src)` / `TileMap.ParseTmxWithLimits(src, limits)` | 解析正交 Tiled `.tmx` XML（支持 CSV、XML `<tile>` 与基于 `lin-community/gzip` 的 base64 raw/zlib/gzip 图层，含解压炸弹与嵌套深度防护，`src/tmx.lin`） |
| `TileAt(layer, tx, ty)` / `TileAtIndex(idx, tx, ty)` | 返回原始 GID（含翻转位）；空图块、越界或层不存在返回 `0` |
| `IsSolid(tx, ty)` | 查询 `(tx, ty)` 是否可碰撞（越界返回 `false`） |
| `Objects()` / `ObjectsNamed(name)` / `ObjectsNamedInto(name, var dst)` | 零拷贝只读对象切片及按名预索引查询 |
| `WorldToTile(wx, wy)` / `TileToWorld(tx, ty)` | 向下取整的世界→瓦片与左上角瓦片→世界坐标互转 |
| `VisibleRange(camX, camY, viewW, viewH)` | 视口相交瓦片半开区间（离屏、非正宽高或非有限值返回空矩形） |
| `StripGidFlags` / `IsFlippedH` / `IsFlippedV` / `IsFlippedD` | Tiled 32 位 GID 翻转标志位辅助函数 |

### 碰撞判定规则

在以下任一条件满足时 `IsSolid(tx, ty)` 返回 `true`：
1. 任意名为 `"collision"`、`"solid"` 或 `"walls"`（ASCII 忽略大小写），或带有布尔自定义属性 `solid = true` / `collidable = true` 的图块层（不限 `visible` 状态）在 `(tx, ty)` 处存在非零 GID。
2. 任意图块层在 `(tx, ty)` 处剥离翻转位后的 GID 对应某个带有布尔属性 `solid = true` / `collidable = true` 的图块集瓦片。

## 性能基准（Performance Baselines）

在 `Lin 0.22.0`（Apple Silicon `aarch64-macos`）下运行 `lin bench --opt speed --time 100ms --samples 3 --compare pre_opt .` 实测（`0.1.6 -> 0.1.7`，`0 unsafe`）：

| 基准项 | 负载 | `0.1.6` 中位数 | `0.1.7` 中位数 | 变化 | 吞吐 | B/op | allocs/op |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchParseTilemap256` | 解析 256×256 正交 JSON（2 个图块层 + 256 个对象） | `2.2 ms`（`337a`） | `1.8 ms` | **-16.9%** | `161.5 MB/s` | `1.2 MB` | `328` |
| `BenchTileAt10k` | 10,000 次 `TileAt("ground", tx, ty)` 查询 | `157.8 us` | `123.5 us` | **-21.7%** | - | `0 B` | `0` |
| `BenchVisibleRange` | 1,000 次 `VisibleRange` 视口裁剪（含负摄像机坐标） | `33.4 us` | `24.0 us` | **-28.2%** | - | `0 B` | `0` |
| `BenchObjectsNamed` | 512 对象地图上 2 次预索引 `ObjectsNamedInto` 查询 | `319.2 ns` | `312.9 ns` | **-2.0%** | - | `0 B` | `0` |

> 说明：`BenchParseTilemap256` 使用严格 RFC 8259 零 DOM 流式解析器（`allowDuplicateKeys: false`、`maxDepth: 128`、`0 unsafe`）与批量 GID 写入；所有查询与视口裁剪热路径均为 `0` 堆分配。

## 开发与校验

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin bench --opt speed --samples 3 --time 100ms .
```

## 已知限制（Known Limitations）

- 支持**正交（orthogonal）** Tiled JSON 与 `.tmx` XML 子集，不覆盖完整 Tiled 规范。
- 不支持等距/交错/六边形地图、无限分块地图（infinite chunked maps）以及 `group` / `imagelayer` 图层。
- JSON 图块层 `data` 需为无符号 32 位整数数组（`encoding` 省略或为 `"csv"`）；`.tmx` XML 图层额外支持 XML `<tile>` 元素以及 `base64`（`raw`/`zlib`/`gzip` 压缩，不支持 `zstd`）。
- 不负责渲染绘制或文件读取；调用方需自行加载地图文本后传入 `TileMap.Parse` 或 `TileMap.ParseTmx`。

## 许可证

基于 [Apache License, Version 2.0](LICENSE) 开源。
