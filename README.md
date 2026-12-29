# tilemap

English | [简体中文](README.zh-CN.md)

Pure-Lin, renderer-agnostic orthogonal [Tiled](https://www.mapeditor.org/) JSON & `.tmx` XML tilemap parser, collision/object query engine, and viewport culler.

- **Pure Lin & Portable**: Zero imports of `std.net`, `std.fs`, `std.time`, or `std.ffi` — compiles cleanly across native targets, `wasm32`, and `js`. Depends only on pure-Lin `lin-community/gzip` (`>=0.3.1`) for zlib/gzip `.tmx` layer decompression.
- **Strict & Bounded Streaming Parsing (`0 unsafe`)**: Enforces RFC 8259 JSON compliance (`allowDuplicateKeys: false`, configurable `maxJsonDepth`, strict escapes/numbers) while streaming tile arrays directly into `List[I64]` with pre-allocation `TilemapLimits` validation and overflow checks.
- **Renderer-Agnostic**: Provides flat row-major tile layers, GID flip flag helpers, collision checks, pre-indexed object lookups, world/tile coordinate conversions, and clamped half-open `VisibleRange` viewport culling.

## Installation

Add `tilemap` to your `lin.toml` (requires [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`):

```toml
[dependencies]
"lin-community/tilemap" = "0.1.5"
```

## Quick Start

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

	// Half-open [minTx, maxTx) x [minTy, maxTy), clamped to [0, width) x [0, height)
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

## API Overview

| Symbol | Description |
| :--- | :--- |
| `TilemapErrorKind` | Enum: `BadJson`, `BadMap`, `LimitExceeded` |
| `TilemapError` | Structured error with `kind: TilemapErrorKind`, `message: String`, `ToString()` |
| `TilemapLimits` | Pre-allocation limits (`maxWidth=4096`, `maxHeight=4096`, `maxLayers=64`, `maxObjects=65536`, `maxTiles=16777216`, `maxInputBytes=33554432`, `maxJsonDepth=128`) |
| `TileRect` | Half-open `[minTx, maxTx) x [minTy, maxTy)` rect with `IsEmpty()`, `Width()`, `Height()` |
| `TileCoord` / `WorldPos` | Integer tile coordinate `(tx, ty)` and continuous world position `(x, y)` |
| `TileLayer` / `MapObject` / `TilesetRef` | Parsed tile layer, objectgroup entity, and tileset metadata |
| `PropertyValue` | Custom property union: `BoolVal`, `IntVal`, `FloatVal`, `StrVal` |
| `TileMap.Parse(src)` | Parses orthogonal Tiled JSON with `TilemapLimits.Default()` |
| `TileMap.ParseWithLimits(src, limits)` | Parses orthogonal Tiled JSON with custom safety budgets |
| `TileMap.ParseTmx(src)` / `TileMap.ParseTmxWithLimits(src, limits)` | Parses orthogonal Tiled `.tmx` XML (CSV, XML `<tile>`, and base64 raw/zlib/gzip layers via `lin-community/gzip`) with decompression-bomb and nesting-depth guards (`src/tmx.lin`) |
| `TileAt(layer, tx, ty)` / `TileAtIndex(idx, tx, ty)` | Returns raw GID (including flip flags), or `0` if empty/OOB/missing |
| `IsSolid(tx, ty)` | Returns `true` if cell is solid via collision layer or solid tileset GID (`false` when OOB) |
| `Objects()` / `ObjectsNamed(name)` / `ObjectsNamedInto(name, var dst)` | Zero-copy slice of all objects or O(matches) pre-indexed lookup by name |
| `WorldToTile(wx, wy)` / `TileToWorld(tx, ty)` | Floor-division world→tile and top-left tile→world conversions |
| `VisibleRange(camX, camY, viewW, viewH)` | Clamped half-open `TileRect` intersecting the viewport (empty rect if off-map/non-positive/non-finite) |
| `StripGidFlags` / `IsFlippedH` / `IsFlippedV` / `IsFlippedD` | Tiled 32-bit GID flip flag helpers (`GID_MASK`, `GID_FLIP_H/V/D`) |

### Solidity Rules

A tile cell `(tx, ty)` is considered solid (`IsSolid(tx, ty) == true`) when either:
1. A tile layer named `"collision"`, `"solid"`, or `"walls"` (ASCII case-insensitive), or carrying a boolean custom property `solid = true` or `collidable = true`, has a non-zero GID at `(tx, ty)` (regardless of layer `visible`).
2. Any tile layer contains a tile whose stripped GID matches a tileset tile carrying boolean custom property `solid = true` or `collidable = true`.

## Performance Baselines

Measured on `Lin 0.22.0-rc.1` (Apple Silicon `aarch64-macos`) using `lin bench --opt speed --samples 5 --time 300ms .` (`0.1.4 -> 0.1.5`, `0 unsafe`):

| Benchmark | Workload | `0.1.4` Median | `0.1.5` Median | Speedup | Throughput | B/op | allocs/op |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchParseTilemap256` | Parse 256×256 orthogonal JSON (2 tile layers + 256 objects) | `20.4 ms` (`7.3 MB / 2427a`) | `1.8 ms` | **11.3×** | `163.8 MB/s` | `1.2 MB` | `337` |
| `BenchObjectsNamed` | 2 pre-indexed `ObjectsNamedInto` calls on 512 objects | `1.7 us` | `269.0 ns` | **6.32×** | - | `0 B` | `0` |
| `BenchTileAt10k` | 10,000 `TileAt("ground", tx, ty)` lookups | `321.7 us` | `124.1 us` | **2.59×** | - | `0 B` | `0` |
| `BenchVisibleRange` | 1,000 `VisibleRange` culls (incl. negative cameras) | `35.1 us` | `27.6 us` | **1.27×** | - | `0 B` | `0` |

> Note: `BenchParseTilemap256` runs our strict zero-DOM RFC 8259 streaming parser (`allowDuplicateKeys: false`, `maxDepth: 128`, `0 unsafe`), eliminating intermediate DOM allocations (`7.3 MB -> 1.2 MB`, `2427 -> 337` allocs); all query and culling hot paths run with `0` heap allocations.

## Development & Verification

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## Known Limitations

- Supports the **orthogonal** Tiled JSON and `.tmx` XML subsets (not the full Tiled specification).
- Does **not** support isometric/staggered/hexagonal orientations, infinite chunked maps, or `group` / `imagelayer` layers.
- JSON tile layer `data` expects an unsigned 32-bit integer array (`encoding` omitted or `"csv"`); `.tmx` XML layers additionally support XML `<tile>` elements and `base64` with `raw`, `zlib`, or `gzip` compression (`zstd` is rejected).
- Performs no rendering or file loading; callers load map bytes using their host environment and pass the string to `TileMap.Parse` or `TileMap.ParseTmx`.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
