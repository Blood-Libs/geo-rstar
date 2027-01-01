# `geo_rstar`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/geo-rstar/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/geo-rstar/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/geo-rstar@v0.2.1 --name geo_rstar`
> **Docs & Benchmarks:** [blood-libs.github.io/geo-rstar/](https://blood-libs.github.io/geo-rstar/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.231 ms | 1.397 ms | **Blood 1.14× faster** |
| WASM32 `Oz` gz | 19.2 KiB | 27.9 KiB | -31% |
| Native ELF / RSS | 201.1 KiB / 2788 KiB | 344.9 KiB / 3276 KiB | -42% ELF |
| LLVM Tests | 28/28 passed (2.36s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure-Blood (`v0.0.26`) 2D geospatial geometry library, spherical/WGS84 geodesic toolkit, GeoJSON (RFC 7946) + WKT codecs, and R\*-tree spatial index — inspired by [`georust/geo`](https://github.com/georust/geo) and [`georust/rstar`](https://github.com/georust/rstar).

- **`caps: []` & `0 unsafe`:** 100% pure computation, zero host I/O, zero FFI, zero external dependencies beyond Blood's `std` (including `std.json` and `std.BinaryHeap`).
- **Portable:** runs identically on Blood's BIR VM, native targets, and `wasm32-unknown-unknown`.

## Installation

Add via Blood package manager (local path or Git once published):

```blood
// package.blood
Package {
    name: "my_app"
    deps: [
        Dep { name: "geo_rstar", source: .Git { url: "https://github.com/Blood-Libs/geo-rstar.git", tag: "v0.2.1" } }
    ]
}
```

## Quick Examples

### Geodesics (Haversine, Vincenty & Always-Convergent WGS84)

```blood
let sao_paulo = geo_rstar.Point.new(-46.633308, -23.550520)
let rio = geo_rstar.Point.new(-43.172896, -22.906847)

let hav_m = geo_rstar.haversine_distance(sao_paulo, rio)
let inv = geo_rstar.geodesic_inverse(sao_paulo, rio)
let roundtrip = geo_rstar.geodesic_direct(sao_paulo, inv.initial_bearing, inv.distance)
```

### Point-in-Polygon, Convex Hull & Simplification

```blood
let poly = geo_rstar.parse_wkt("POLYGON ((0 0, 10 0, 10 10, 0 10, 0 0), (2 2, 2 4, 4 4, 4 2, 2 2))")?
match poly {
    .Polygon(p) => {
        let pos = geo_rstar.point_in_polygon_pos(geo_rstar.Point.new(3.0, 3.0), p) // .Outside (inside hole)
        let area = geo_rstar.unsigned_area_polygon(p)                              // 84.0
        let simplified = geo_rstar.simplify_rdp_polygon(p, 0.5)
    },
    _ => (),
}
```

### R\*-tree Spatial Index (STR Bulk Load, Dynamic R\* Insert & Best-First k-NN)

```blood
let pts: Vec<geo_rstar.Point> = [
    geo_rstar.Point.new(0.0, 0.0),
    geo_rstar.Point.new(5.0, 5.0),
    geo_rstar.Point.new(10.0, 2.0),
]
let tree = geo_rstar.RTree.bulk_load<geo_rstar.Point>(move pts)
tree.insert(geo_rstar.Point.new(4.0, 4.5))

let nearest_2 = tree.nearest_neighbors_k(geo_rstar.Coord.new(4.2, 4.6), 2)
let in_box = tree.locate_in_envelope_intersecting(geo_rstar.Aabb.from_bounds(0.0, 0.0, 6.0, 6.0))
```

### GeoJSON (RFC 7946) & WKT Codecs

```blood
let gj = geo_rstar.parse_geojson(r#"{"type":"Feature","id":"sp","geometry":{"type":"Point","coordinates":[-46.63,-23.55]},"properties":{"name":"São Paulo"}}"#)?
let serialized = geo_rstar.to_geojson(gj)
let geom = geo_rstar.parse_wkt("MULTIPOLYGON (((0 0, 4 0, 4 4, 0 4, 0 0)))")?
let wkt_out = geo_rstar.to_wkt(geom)
```

## Architecture & Module Map

| File | Responsibility |
|---|---|
| `types.blood` | `Coord`, `Point`, `Line`, `LineString`, `Polygon` (exterior + holes), `MultiPoint`, `MultiLineString`, `MultiPolygon`, `Rect`, `Aabb`, `Geometry`, `GeometryCollection`, `bounding_rect`, OGC `validate()` |
| `predicates.blood` | Exact Shewchuk adaptive-precision `orient2d` (`CounterClockwise` / `Clockwise` / `Collinear`) and `ring_winding_order` |
| `euclidean.blood` | Overflow-safe Euclidean distances (`point`, `line`, `linestring`, `polygon`), lengths, and `closest_point` |
| `geodesic.blood` | Haversine (distance, bearing, destination, intermediate, length), strict Vincenty (inverse/direct/length), and always-convergent Karney-style WGS84 geodesic solver (poles, antimeridian, near/exact antipodes) |
| `area.blood` | Shifted Shoelace planar area, Chamberlain-Duquette spherical area, exact spherical excess area, and OGC dimensionality-weighted centroids |
| `topology.blood` | Winding-number `point_in_polygon_pos` (exact boundary & holes), `contains`, `covers`, `intersects`, and Andrew's monotone-chain `convex_hull` |
| `simplify.blood` | Ramer-Douglas-Peucker (`simplify_rdp_*`), Visvalingam-Whyatt (`simplify_vw_*`), and R\*-tree topology-preserving Visvalingam-Whyatt (`simplify_vw_preserve_*`) |
| `affine.blood` | `AffineTransform` 2×3 matrix, `translate`, `scale`, `scale_around`, `rotate_deg`, `rotate_around_deg` |
| `rtree.blood` | Arena-backed `RTree<T>`, `SpatialObject`, `PointDistance`, `GeomWithData<G, D>`, `CachedEnvelope<T>`, STR bulk loading, Beckmann R\*-tree insert/reinsert/split, removal, envelope/radius queries, and min-heap best-first k-NN |
| `geojson.blood` | Full RFC 7946 parser & `std.json.Writer` serializer (`Geometry`, `Feature`, `FeatureCollection`, `id`, `properties`, `bbox`) |
| `wkt.blood` | Recursive-descent OGC WKT parser & canonical formatter (`POINT`, `LINESTRING`, `POLYGON`, `MULTI*`, `GEOMETRYCOLLECTION`, `EMPTY`) |

## Feature Coverage vs Upstream (`georust/geo` & `georust/rstar`)

| Area | Feature | Status | Notes |
|---|---|---|---|
| **Primitives** | All 2D geometry types + `Rect` + `Aabb` + `GeometryCollection` | Implemented | Plus `Geometry.PointEmpty` for lossless WKT `POINT EMPTY` |
| **Predicates** | Exact adaptive `orient2d` (Shewchuk) | Implemented | Uses `std.f64.fma` + IEEE-754 expansion arithmetic |
| **Euclidean** | Point/Line/LineString/Polygon distance, length, `closest_point` | Implemented | Overflow-safe projection (passes `geo` #1606 at `1e307`) |
| **Spherical** | Haversine distance, bearing, destination, slerp, length | Implemented | Default `MEAN_EARTH_RADIUS = 6_371_008.8 m` (GRS80 R1) |
| **Ellipsoidal** | Strict Vincenty direct/inverse + Karney-style polar/antipodal WGS84 | Implemented | Converges across antimeridian, poles, and antipodes |
| **Area / Centroid** | Shoelace planar, Chamberlain-Duquette, spherical excess, centroids | Implemented | Dimensionality precedence (2D > 1D > 0D), hole subtraction |
| **Topology** | Winding-number `point_in_polygon`, `contains`, `covers`, `intersects`, `convex_hull` | Implemented | Concave polygons, holes, exact edge/vertex boundary |
| **Simplification** | Douglas-Peucker, Visvalingam-Whyatt, topology-preserving VW | Implemented | Topology-preserving VW uses our own `RTree` |
| **Affine** | `translate`, `scale`, `rotate`, general 2×3 `AffineTransform` | Implemented | Across all `Geometry` variants |
| **R\*-tree** | STR bulk load, R\* insert/reinsert/split, remove, envelope/radius, best-first k-NN | Implemented | Min-heap (`std.BinaryHeap<std.Reverse<_>>`), minimax 1-NN pruning |
| **Codecs** | GeoJSON (RFC 7946) + WKT (OGC SFA 1.2) | Implemented | Pure `std.json` + zero-alloc WKT byte lexer |
| **Phase 2 / Not Included** | Full DE-9IM `Relate`, boolean polygon clipping (`BooleanOps`), Delaunay/Voronoi, PROJ CRS transforms, N-dimensional (>2D) R\*-tree | Out of scope | Documented for future extension; R\*-tree is specialized to 2D `f64` |

## Testing & Verification

Isolate the Blood store and package cache outside the package directory and run:

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.1` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `georust/geo` 0.34.0 + `georust/rstar` 0.14.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`18269501684986241359`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** STR bulk-load a 3,000-point R*-tree, run 400 envelope queries + 150 kNN (`k=8`) queries, 500×40 polygon `contains`, `convex_hull`, Douglas-Peucker `simplify`, signed area, and 600 WGS84 Haversine distances.

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.231 ms/call | 1.397 ms/call | **Blood 1.14× faster** |
| **`v0.1.0` → `v0.2.1` speedup** | `3.015 ms` → **`1.231 ms`** | — | **2.45× faster** (2.07× in WASM) |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2788 KiB | 3276 KiB | -15% |
| **Native ELF binary** (stripped release) | 201.1 KiB | 344.9 KiB | -42% |
| **Release build time** (cold) | 2.1s | 16.8s | 8.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.561 ms/call | 2.399 ms/call | **Blood 1.54× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 58.1 KiB / **23.3 KiB** | 72.1 KiB / 29.6 KiB | -21% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 41.0 KiB / **19.2 KiB** | 61.7 KiB / 27.9 KiB | -31% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=28 executed=28 passed=28 failed=0 skipped=0 refused=0` (2.36s) | — | 0 failed, 0 refused |

> **Honest note:** Across `v0.2.0`→`v0.2.1`, a flat `child_pool` arena, 40B `ChildRef`, in-place STR quickselect, 4-wide unrolled point-in-polygon, zero-heap stack kNN (`k <= 32`), and `@overflow(wrap)` achieved a **2.45× speedup** over `v0.1.0` (`3.015 ms` → `1.231 ms`), beating Rust `georust` by **1.14× natively** and **1.54× in WASM32**, in just **`19.2 KiB`** `Oz` gzipped WASM (-31%), -42% ELF, and -15% RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream credits (`georust/geo` and `georust/rstar`) and algorithmic references.
