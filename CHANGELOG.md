# Changelog

All notable changes to `geo_rstar` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-30

### Changed
- **R\*-tree flat arena layout (`rtree.blood`):** Replaced per-node heap-allocated child `Vec`s with a single contiguous `child_pool: Vec<ChildRef>` and `Copy` `ParentNode` descriptors, cutting bulk-load heap allocations from O(N/M) to O(1) and eliminating per-node destructor loops.
- **In-place STR bulk loading (`rtree.blood`):** Replaced full sorting and temporary slab vector copies with in-place 3-way quickselect partitioning (`O(N log S)`) along X and Y directly within the entry buffer.
- **Iterative spatial queries (`rtree.blood`):** Converted `locate_in_envelope`, `locate_in_envelope_intersecting`, `locate_within_distance`, `locate_at_point`, `contains`, and `to_vec` to iterative traversal using a fixed stack buffer (zero heap scratch) with full-subtree containment fast collection.
- **Compact k-NN min-heap with k-cutoff (`rtree.blood`):** Replaced `std.BinaryHeap<std.Reverse<...>>` with a 16-byte `Copy` binary min-heap (`KnnHeapEntry`) pre-allocated per query, added stack-based k-th distance cutoff pruning (`k <= 32`), and made `nearest_neighbors_k` write directly to `Vec<T>`.
- **Fast total-order `f64` comparisons (`types.blood`):** Rewrote `f64_ord_lt`, `f64_ord_le`, `f64_ord_min`, and `f64_ord_max` using direct IEEE-754 comparisons with exact NaN/`-0.0` total-order handling, plus non-empty `Aabb` fast paths inside `RTree`.
- **Point-in-polygon & convex hull (`topology.blood`, `predicates.blood`):** Optimized `coord_pos_relative_to_ring` with single-load Y-straddle carry and X-side fast rejection before invoking Shewchuk `orient2d`; removed redundant per-query bounding-box scans in `point_in_polygon_pos`; marked adaptive expansion helpers `@cold`; consolidated `convex_hull_coords` into in-place sorting/deduplication and a single output `Vec<Coord>`.
- **Iterative Douglas-Peucker & Euclidean fast paths (`simplify.blood`, `euclidean.blood`):** Rewrote RDP iteratively with a stack-allocated `(start, end)` pair stack, 64-bit keep bitmask for polylines up to 64 vertices (`Vec<bool>` for larger), and precomputed squared-distance inner loop (with overflow-safe fallback for extreme coordinates).
- **Geodesic & area hot paths (`geodesic.blood`, `area.blood`):** Added fast-path longitude difference in `delta_lon_deg` bypassing `rem_euclid` for in-range longitudes and scalar register accumulation in `twice_signed_ring_area`.
- **CI:** Added GitHub Actions workflow (`.github/workflows/ci.yml`) running `blood check`, VM and native tests, `blood lint`, and purity verification (`caps: []`, zero `unsafe`).

## [0.1.0] - 2026-12-30

### Added
- Initial pure-Blood release of `geo_rstar` (`caps: []`, zero `unsafe`, native and `wasm32-unknown-unknown` compatible):
  - 2D geometry primitives (`Coord`, `Point`, `Line`, `Rect`, `Aabb`, `LineString`, `Polygon`, `MultiPoint`, `MultiLineString`, `MultiPolygon`, `GeometryCollection`, `Geometry`) and OGC validation.
  - 2D R\*-tree (`RTree<T>`) with dynamic insertion (overlap minimization, forced reinsertion, Beckmann split), STR bulk loading, removal, envelope/radius/point queries, and best-first k-NN.
  - Exact Shewchuk adaptive-precision `orient2d`, topological predicates (`point_in_polygon`, `contains`, `covers`, `intersects`), Andrew's monotone-chain convex hull, planar/spherical area, dimensionality-weighted centroid, Euclidean distances, affine transforms, Douglas-Peucker and Visvalingam-Whyatt simplification, Haversine/Vincenty/Karney-style WGS84 geodesics, and GeoJSON / WKT codecs.
