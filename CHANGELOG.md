# Changelog

## [0.5.2](https://github.com/andrewtryder/unifi-netwatcher/compare/v0.5.1...v0.5.2) (2026-12-20)


### Bug Fixes

* **docker:** build frontend assets on the native build platform ([#85](https://github.com/andrewtryder/unifi-netwatcher/issues/85)) ([f9f5c15](https://github.com/andrewtryder/unifi-netwatcher/commit/f9f5c15e83c1e66158fd3b871655545ceb2486f8))
* **docker:** run builder and runtime on Python 3.15 ([#86](https://github.com/andrewtryder/unifi-netwatcher/issues/86)) ([c3b1991](https://github.com/andrewtryder/unifi-netwatcher/commit/c3b19915542a65e347189f0ac3d9c581a2b47a97))
* stop returning exception details from UniFi connection test ([#84](https://github.com/andrewtryder/unifi-netwatcher/issues/84)) ([3fe4e91](https://github.com/andrewtryder/unifi-netwatcher/commit/3fe4e913fb8658bd73089ee1489852820dbde727))

## [0.5.1](https://github.com/andrewtryder/unifi-netwatcher/compare/v0.5.0...v0.5.1) (2026-11-10)


### Bug Fixes

* **docker:** strip unused base pip packages and automate uv.lock release sync ([#69](https://github.com/andrewtryder/unifi-netwatcher/issues/69)) ([0359e42](https://github.com/andrewtryder/unifi-netwatcher/commit/0359e42881429d74ae99c0f1cdb8db31d2a1ab34))

## [0.5.0](https://github.com/andrewtryder/unifi-netwatcher/compare/v0.4.0...v0.5.0) (2026-11-09)


### Features

* **devices:** add connection history and timeline UI ([#66](https://github.com/andrewtryder/unifi-netwatcher/issues/66)) ([518d168](https://github.com/andrewtryder/unifi-netwatcher/commit/518d168ad478de08f6f84710a4326f2a1dc0d9bd))
* **devices:** add independent connectivity state and transition events ([#61](https://github.com/andrewtryder/unifi-netwatcher/issues/61)) ([1f46f27](https://github.com/andrewtryder/unifi-netwatcher/commit/1f46f275d5e85ee4c273399daebcc75b3aa3383f))
* **devices:** track roaming and network changes ([#65](https://github.com/andrewtryder/unifi-netwatcher/issues/65)) ([fbf9eb0](https://github.com/andrewtryder/unifi-netwatcher/commit/fbf9eb0b4e895a972ce663bfcbe70be9b51d3714))
* **notifications:** add configurable behavioral notification rules ([#64](https://github.com/andrewtryder/unifi-netwatcher/issues/64)) ([91930f8](https://github.com/andrewtryder/unifi-netwatcher/commit/91930f8d8c0bd7eba2de586080077bee4668ecbe))

## [0.4.0](https://github.com/andrewtryder/unifi-netwatcher/compare/v0.3.2...v0.4.0) (2026-11-09)


### Features

* **notifications:** add unified Apprise provider adapter ([#56](https://github.com/andrewtryder/unifi-netwatcher/issues/56)) ([c3fe9e8](https://github.com/andrewtryder/unifi-netwatcher/commit/c3fe9e8c9042354b743c6f29d8c4bff3e31f0ade))
* **unifi:** expose adapter capabilities and connection status in UI ([#60](https://github.com/andrewtryder/unifi-netwatcher/issues/60)) ([d2f927e](https://github.com/andrewtryder/unifi-netwatcher/commit/d2f927e109013b387a9dfb399861d9245f9e7644))
* **unifi:** support official network integration API and API key authentication ([#59](https://github.com/andrewtryder/unifi-netwatcher/issues/59)) ([a5b658e](https://github.com/andrewtryder/unifi-netwatcher/commit/a5b658e56c89f548ac4dfc97f99ee346a2fcf845))

## [0.3.2](https://github.com/andrewtryder/unifi-netwatcher/compare/v0.3.1...v0.3.2) (2026-09-20)


### Bug Fixes

* **security:** remediate CodeQL alert [#4](https://github.com/andrewtryder/unifi-netwatcher/issues/4) stack trace exposure ([#36](https://github.com/andrewtryder/unifi-netwatcher/issues/36)) ([03f942f](https://github.com/andrewtryder/unifi-netwatcher/commit/03f942fa0e9df5320f0cef83c63002da0ad90418))

## [0.3.1](https://github.com/andrewtryder/unifi-netwatcher/compare/v0.3.0...v0.3.1) (2026-09-20)


### Bug Fixes

* **security:** remediate CodeQL alerts + bump all dependencies ([04d1036](https://github.com/andrewtryder/unifi-netwatcher/commit/04d1036d3c093688af30aff47f20dc4636352c57))

## [0.3.0](https://github.com/andrewtryder/unifi-netwatcher/compare/v0.2.0...v0.3.0) (2026-08-05)


### Features

* dashboard telemetry, access control, scan perf, and retention ([#15](https://github.com/andrewtryder/unifi-netwatcher/issues/15)) ([12c894b](https://github.com/andrewtryder/unifi-netwatcher/commit/12c894bf3b5ba2e76ae33c12e78280810c026e83))
* harden LAN release-candidate defaults and recovery paths ([#21](https://github.com/andrewtryder/unifi-netwatcher/issues/21)) ([e716728](https://github.com/andrewtryder/unifi-netwatcher/commit/e716728e9530e946537c780f51a57f9bf560cc5d))
* harden release security controls and supply chain ([#20](https://github.com/andrewtryder/unifi-netwatcher/issues/20)) ([d1f64c0](https://github.com/andrewtryder/unifi-netwatcher/commit/d1f64c05e244194f4513e7a43bb49fa7207b9e8e))

## [0.2.0](https://github.com/andrewtryder/unifi-netwatcher/compare/v0.1.0...v0.2.0) (2026-07-01)


### Features

* Add local OUI database for vendor lookups ([36b01f2](https://github.com/andrewtryder/unifi-netwatcher/commit/36b01f28b643ed054611221808904393c89363b2))
* Add local OUI database for vendor lookups ([66a30b3](https://github.com/andrewtryder/unifi-netwatcher/commit/66a30b3b67790ba71c4c50e8f4b753a477d83d24))
* add release automation and simplify Docker deployment ([82c1c94](https://github.com/andrewtryder/unifi-netwatcher/commit/82c1c94335c275c0c42f7d3f4cd2e91d12b3cfd4))
* complete Milestone 2 - UniFi Scanner and Storage ([7b9292a](https://github.com/andrewtryder/unifi-netwatcher/commit/7b9292abe15b05f24f2569a554ef75cc85c6da14))
* complete Milestones 3 and 4 - UI and Notifications ([e5223b9](https://github.com/andrewtryder/unifi-netwatcher/commit/e5223b917985196691704c487a670cd6a9165854))
* complete Milestones 5, 6, and 7 - Tools, Blocking, and Polish ([e26a034](https://github.com/andrewtryder/unifi-netwatcher/commit/e26a03415860c0e168cab731c26e0a6bb971a6e3))
* initialize unifi-netwatcher MVP skeleton ([df670ef](https://github.com/andrewtryder/unifi-netwatcher/commit/df670ef6ff90d1f0868d3490d12fe27c7954f2d5))
* release automation and simplified Docker deployment ([152a30b](https://github.com/andrewtryder/unifi-netwatcher/commit/152a30b129eceb04868c0b74ea85751f38f77152))

## Changelog
