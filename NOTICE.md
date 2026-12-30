# Third-Party Notices and Attribution

This package (`geo_rstar`) is an independent, clean-room implementation written in Blood (`v0.0.26`),
inspired by the APIs, geometry models, algorithms, and test vectors of the Rust `georust/geo` and
`georust/rstar` projects.

## Upstream Reference Libraries

### 1. `georust/geo`
- **Repository:** <https://github.com/georust/geo>
- **Commit Studied:** `7ef0932b858a90fcfcbd89f229fbb2a7e5c56dce` (2026-12-15)
- **Original License:** Dual-licensed under MIT OR Apache-2.0
- **Original Copyright:** Copyright (c) 2017 The GeoRust Project Developers

### 2. `georust/rstar`
- **Repository:** <https://github.com/georust/rstar>
- **Commit Studied:** `940b2b5d37557a2597e0e29462c5ccee12bd6050` (2026-12-27)
- **Original License:** Dual-licensed under MIT OR Apache-2.0
- **Original Copyright:** Copyright (c) 2018 The rstar project developers

## Algorithmic & Standards References

- **Adaptive `orient2d`:** Jonathan Richard Shewchuk, *"Adaptive Precision Floating-Point Arithmetic and Fast Robust Geometric Predicates"*, Discrete & Computational Geometry 18(3), 1997 (public domain).
- **R*-tree:** Norbert Beckmann, Hans-Peter Kriegel, Ralf Schneider, Bernhard Seeger, *"The R\*-tree: An Efficient and Robust Access Method for Points and Rectangles"*, ACM SIGMOD 1990.
- **STR Bulk Loading:** Scott T. Leutenegger, Mario A. Lopez, Jeffrey Edgington, *"STR: A Simple and Efficient Algorithm for R-Tree Packing"*, IEEE ICDE 1997.
- **Best-First k-NN & Minimax Pruning:** Gisli R. Hjaltason, Hanan Samet, *"Distance Browsing in Spatial Databases"*, ACM TODS 1999; Nick Roussopoulos, Stephen Kelley, Frédéric Vincent, *"Nearest Neighbor Queries"*, ACM SIGMOD 1995.
- **Geodesics:** Thaddeus Vincenty, *"Direct and Inverse Solutions of Geodesics on the Ellipsoid with Application of Nested Equations"*, Survey Review 1975; Charles F. F. Karney, *"Algorithms for Geodesics"*, Journal of Geodesy 87(1), 2013.
- **Spherical Area:** Robert G. Chamberlain, William H. Duquette, *"Some Algorithms for Polygons on a Sphere"*, JPL Publication 07-03, 2007.
- **Codecs:** IETF RFC 7946 (The GeoJSON Format); OGC 06-103r4 (Simple Feature Access — Well-Known Text).

## Independent Port Notice

All `.blood` source files in this repository are written natively in pure Blood (`caps: []`,
`0 unsafe`, zero FFI, zero external packages beyond Blood's `std`). No Rust source code or compiled
artifacts are redistributed here.
