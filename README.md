# deepin-pdfium

Shared, build-ready source snapshot for the DDE 6.3 desktop.

Upstream project: https://github.com/linuxdeepin/deepin-pdfium

This repository is **not** the upstream project page.  It exists so the same
source tree can be consumed by both targets of this project: the Gentoo
overlay and the Ubuntu 26.04 packaging.

- Gentoo: https://github.com/Gentoo-deepinDE/dde-overlay
- Ubuntu 26.04: https://github.com/Gentoo-deepinDE/ubuntu-dde

The patches maintained in `dde-overlay` are already merged here, and the tree
contains no `debian/` directory.  Debian packaging lives in
`ubuntu-dde/packages/deepin-pdfium/debian/`.  Upstream README files are kept as
`README.upstream*.md`.

Snapshot: 1.6.0 (new self-contained PDF engine). GCC 16 compatibility: include
`<cstdint>` in `src/engine/base/textstr.cpp`.
