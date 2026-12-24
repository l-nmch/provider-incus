# Changelog

## [0.1.10](https://github.com/l-nmch/provider-incus/compare/v0.1.9...v0.1.10) (2026-12-24)


### Bug Fixes

* **deps:** update all non-major go dependencies ([f2efd47](https://github.com/l-nmch/provider-incus/commit/f2efd47831cce5d1bd248d9e787a9ed47c5793b3))

## [0.1.9](https://github.com/l-nmch/provider-incus/compare/v0.1.8...v0.1.9) (2026-11-27)


### Bug Fixes

* **deps:** update all non-major go dependencies ([b05b0cc](https://github.com/l-nmch/provider-incus/commit/b05b0cc5b55ec29a1204120bba6e72dde9d08eba))
* **deps:** update all non-major go dependencies ([cabebd1](https://github.com/l-nmch/provider-incus/commit/cabebd1d164f49e2d6571b0f2d5518abda9eb7d9))
* **deps:** update kubernetes patches to v0.37.3 ([aca8587](https://github.com/l-nmch/provider-incus/commit/aca85870db78b8c9f7c5691dd481b9be9d6d38a4))
* **deps:** update kubernetes patches to v0.37.3 ([257bb5c](https://github.com/l-nmch/provider-incus/commit/257bb5c0508828b0b2c4aa2042a24a174e941384))

## [0.1.8](https://github.com/l-nmch/provider-incus/compare/v0.1.7...v0.1.8) (2026-11-24)


### Bug Fixes

* **deps:** update module sigs.k8s.io/controller-runtime to v0.25.3 ([3dbc906](https://github.com/l-nmch/provider-incus/commit/3dbc906bec00d83c545874faa11c68570153c286))
* **deps:** update module sigs.k8s.io/controller-runtime to v0.25.3 ([0f84253](https://github.com/l-nmch/provider-incus/commit/0f84253a77697f7fb371d77868a5d5a800f15e70))

## [0.1.7](https://github.com/l-nmch/provider-incus/compare/v0.1.6...v0.1.7) (2026-10-29)


### Bug Fixes

* **deps:** update kubernetes monorepo to v0.37.2 ([ae17cd1](https://github.com/l-nmch/provider-incus/commit/ae17cd1992312c22b15a97c3462a94c3d63f8285))
* **deps:** update kubernetes monorepo to v0.37.2 ([80cb0b4](https://github.com/l-nmch/provider-incus/commit/80cb0b4857c42017c00587adaa2a83a06edce3f2))

## [0.1.6](https://github.com/l-nmch/provider-incus/compare/v0.1.5...v0.1.6) (2026-10-27)


### Bug Fixes

* **deps:** update all non-major go dependencies ([8964293](https://github.com/l-nmch/provider-incus/commit/8964293ba40d88a843e9169b63509fbfe29079bb))
* **deps:** update all non-major go dependencies ([044460d](https://github.com/l-nmch/provider-incus/commit/044460d0dc9f8307e6f5d9f2c9493b6cae6289e3))
* **deps:** update k8s.io/utils digest to ca04ba5 ([001ec63](https://github.com/l-nmch/provider-incus/commit/001ec635f6f83f86d6dc3f629c10b65a2abdae09))
* **deps:** update k8s.io/utils digest to ca04ba5 ([a3bfed4](https://github.com/l-nmch/provider-incus/commit/a3bfed4f853f73daf1f802105932f871fd6157e6))

## 0.1.5

- Update terraform-provider-incus to v1.2.1, built from source with Go 1.26.10
  and golang.org/x/net v0.60.0 instead of using the released binary, which
  carries the vulnerable Go standard library and golang.org/x/net.
- Build with Go 1.26.10 and golang.org/x/net v0.60.0, which fix the Go
  standard library and HTTP/2 vulnerabilities reported by govulncheck.
- Update Upjet to v2.5.1, which fixes null and empty collections being treated
  as drift, and crossplane-runtime to the stable v2.4.3.

## 0.1.4

- Fix `Image` never syncing when it references a project (or has an external
  name that isn't `<remote>:<fingerprint>`): the Terraform provider crashed on
  every refresh (#1).
- Fix cluster-wide pools and networks with resolved references possibly being
  updated instead of created in an Incus cluster (same root cause as #1).
- Add `imageRef`/`imageSelector` to `Instance`, to create an instance after a
  managed `Image` and from its fingerprint (#2).
- An image can be imported by setting its external name to its fingerprint.

## 0.1.3

- Marketplace README with installation and configuration steps, and a
  dedicated icon, published through the package metadata.

## 0.1.2

- Packaging only, superseded by v0.1.3.

## 0.1.1

First release. All 21 resources of terraform-provider-incus v1.2.0, namespaced
and cluster-scoped, for Crossplane v2.
