# [1.1.0](https://github.com/CoCreateJS/.github/compare/v1.0.0...v1.1.0) (2026-12-10)


### Bug Fixes

* **http3:** update QUIC and HTTP transport modules ([4e4b279](https://github.com/CoCreateJS/.github/commit/4e4b279511e98c1838312772ac98d68c3ef13302))
* **tcp:** initialize under worker bootstrap ([0872760](https://github.com/CoCreateJS/.github/commit/087276045a0124f31ea597dd0abc2fd4ddc0663f))
* update child repository pointers ([bfbe426](https://github.com/CoCreateJS/.github/commit/bfbe426c21b899c8abb1bdc374e1a0be166a75ce))
* update dependency references and release automation ([64c4a43](https://github.com/CoCreateJS/.github/commit/64c4a438950552f30ce7e8da92d62caefe1260d6))


### Features

* add CoCreate DNS submodule ([964242e](https://github.com/CoCreateJS/.github/commit/964242e0bb29cfa002549de2c2b1d5cb96376be5))
* **autoscaling:** connect socket presence to geographic placement ([13e4c03](https://github.com/CoCreateJS/.github/commit/13e4c0332e4de36054ad90b2784950e2d17c7bce))
* consolidate awareness and socket lifecycle ([d3af8e4](https://github.com/CoCreateJS/.github/commit/d3af8e4de4badf41ae9a71059648342be7a60f7e))
* **db:** add native geospatial query primitives ([493ee42](https://github.com/CoCreateJS/.github/commit/493ee42d9d5b78fead89705f076366f8ede5c1b6))
* **fetch:** register Fetch module submodule ([0b17f84](https://github.com/CoCreateJS/.github/commit/0b17f846db387a8e27749f853bd943ed098f0161))
* **http:** link standalone HTTP and config-driven ports ([2b8dc13](https://github.com/CoCreateJS/.github/commit/2b8dc138baf05892d11d25fcd608427b76ed9fe4))
* **kms:** update native passkey implementation ([1851fd4](https://github.com/CoCreateJS/.github/commit/1851fd409efc395515d6329dd52661fbf99c0d81))
* **smtp:** register SMTP module and sync refs ([28a3f6f](https://github.com/CoCreateJS/.github/commit/28a3f6f9181de72cfb26e38ea4b3a7d0b8180321))
* **tcp:** add independent TCP routing module ([0e279ce](https://github.com/CoCreateJS/.github/commit/0e279cef8ea03bc01e762e0a129e5b9b8dc40cd5))
* **udp:** register transport and DNS forwarding ([867db1c](https://github.com/CoCreateJS/.github/commit/867db1cf1a044531b4ebbf890735367015af6308))
* update authentication module references ([385da4a](https://github.com/CoCreateJS/.github/commit/385da4aa73371ee12b98d0c9adb0a64cb9947fd1))

# 1.0.0 (2026-12-04)


* feat!: rename identity fields to camelCase ([8a618db](https://github.com/CoCreateJS/.github/commit/8a618db8a5329c9e843564f69b59f284480f9809))


### Bug Fixes

* align CoCreate workspace with DB namespace ([572684b](https://github.com/CoCreateJS/.github/commit/572684b3564753fdbf7785e043b31291cfb04675))
* **app:** align API key authorization seed ([9742d98](https://github.com/CoCreateJS/.github/commit/9742d9816b5ca5045f238bfeb6db0e8e1791d380))
* standardize execute payloads across modules ([56f4863](https://github.com/CoCreateJS/.github/commit/56f486329ae1b6f17f93aff1dc820150a8d32f1e))
* **users:** use password type for credential keys ([d160c90](https://github.com/CoCreateJS/.github/commit/d160c90ebf90290478a76aaa5de79b81eefdabc1))


### Features

* **cluster:** resolve server and worker destinations ([3c39be7](https://github.com/CoCreateJS/.github/commit/3c39be741955aaa2577582f0f3942f45041bb97f))
* **cluster:** resolve TCP config per connection ([cb8401a](https://github.com/CoCreateJS/.github/commit/cb8401a0bffac255a81701af7114f3d7896a8a47))
* **workflow:** standardize execute contract ([5d97369](https://github.com/CoCreateJS/.github/commit/5d9736916693602ca663b8c9be0b243e1cc76d26))


### BREAKING CHANGES

* Replace organization_id and user_id contracts with organizationId and userId across CoCreateJS.
