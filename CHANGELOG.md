# Change Log

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## [6.3.6](https://github.com/Kajabi/sage-lib/compare/v6.3.5...v6.3.6) (2026-12-16)


### Bug Fixes

* **fonts:** match Inter local() names to their weights ([d7ed9a7](https://github.com/Kajabi/sage-lib/commit/d7ed9a7c5f6afa5c4e87b7bc274e2642c7559d4f)), closes [#2038](https://github.com/Kajabi/sage-lib/issues/2038)





## [6.3.5](https://github.com/Kajabi/sage-lib/compare/v6.3.4...v6.3.5) (2026-10-29)


### Bug Fixes

* **icons:** name icon-only links, tabs and choices without the icon ([#2225](https://github.com/Kajabi/sage-lib/issues/2225)) ([#2226](https://github.com/Kajabi/sage-lib/issues/2226)) ([0262946](https://github.com/Kajabi/sage-lib/commit/02629468ecaf1064048a72a545124511720ee2c1))





## [6.3.4](https://github.com/Kajabi/sage-lib/compare/v6.3.3...v6.3.4) (2026-10-26)


### Bug Fixes

* **icons:** keep pds-icon names out of accessible names ([#2223](https://github.com/Kajabi/sage-lib/issues/2223)) ([bd0468a](https://github.com/Kajabi/sage-lib/commit/bd0468a87b3ab61420f266a9c86580f2bbcb13d1))





## [6.3.3](https://github.com/Kajabi/sage-lib/compare/v6.3.2...v6.3.3) (2026-08-07)


### Bug Fixes

* **sage-system:** make Sage global init order-independent ([6e6128d](https://github.com/Kajabi/sage-lib/commit/6e6128d7dec53363fbf76833ff2cafddb78b7dbd))


### Features

* **alert:** add dismissLabel prop for i18n pass-through (pilot) ([#2211](https://github.com/Kajabi/sage-lib/issues/2211)) ([8b6a9ba](https://github.com/Kajabi/sage-lib/commit/8b6a9babeb48a46040179d795c7b96890727dfc4))
* **ci:** migrate CI workflows to Depot runners (PE-3158) ([#2210](https://github.com/Kajabi/sage-lib/issues/2210)) ([21b0346](https://github.com/Kajabi/sage-lib/commit/21b034637d01914df84bed35b6cd278cec02113d))





## [6.3.2](https://github.com/Kajabi/sage-lib/compare/v6.3.1...v6.3.2) (2026-08-07)

**Note:** Version bump only for package root





## [6.3.1](https://github.com/Kajabi/sage-lib/compare/v6.3.0...v6.3.1) (2026-06-18)


### Bug Fixes

* **sage-system:** make Sage global init order-independent ([db9caa2](https://github.com/Kajabi/sage-lib/commit/db9caa24ba0dc0b75413b799c1156cdd49b91516))





# [6.3.0](https://github.com/Kajabi/sage-lib/compare/v6.2.31...v6.3.0) (2026-06-16)


### Bug Fixes

* **avatar:** use semantic token ([#2171](https://github.com/Kajabi/sage-lib/issues/2171)) ([2a0d304](https://github.com/Kajabi/sage-lib/commit/2a0d3044ee030af505b04dd7e1647cea2b3881a2))
* **docs:** add yaml-dev to Alpine image for psych native build ([7edab12](https://github.com/Kajabi/sage-lib/commit/7edab12dd6a24e1f01a97dc84238056cb0b23b00))
* **docs:** bump nokogiri and restore darwin platforms for local dev ([847baba](https://github.com/Kajabi/sage-lib/commit/847baba2d06a4d9fdea80ebeb4116ea436e5ad7c))
* **docs:** fully replace rails_12factor behavior and fix lockfile platforms ([7677d49](https://github.com/Kajabi/sage-lib/commit/7677d49002e672e518ceba572e54434119446317))
* **docs:** run yarn install before assets:precompile in Dockerfile ([9567b29](https://github.com/Kajabi/sage-lib/commit/9567b29a9a57efc7075496a3527a61316811da15))
* **popover:** null-guard handlers to prevent unhandled TypeErrors ([7b289b4](https://github.com/Kajabi/sage-lib/commit/7b289b44049f04ddd0843707eb96f0c80a04c974))
* **popover:** null-guard remaining deref sites in handleClick/open/close ([fb35905](https://github.com/Kajabi/sage-lib/commit/fb359054a926aa5a08c4402473612671adcec6bc))
* **popover:** scope handleClick null-guard to the trigger branch only ([10c34ad](https://github.com/Kajabi/sage-lib/commit/10c34ad9c908084b97d3de008abb6516f2cab049))
* **release:** pin origin remote to PAT to bypass branch protection ([dc53ff4](https://github.com/Kajabi/sage-lib/commit/dc53ff4b5163696a4debe86c9beebf43c6caa12d))
* **release:** use main's GITHUB_TOKEN publish auth in back-merge ([4cf1309](https://github.com/Kajabi/sage-lib/commit/4cf1309d6175bb8fd9ba9acb291551254fb2bdd2))
* **sage-system:** null-guard DOM lookups across init/event handlers ([49811fc](https://github.com/Kajabi/sage-lib/commit/49811fc5b13080cbd44fb01fb01f5b532005c02e))


### Features

* **hero:** add shadow prop ([#2170](https://github.com/Kajabi/sage-lib/issues/2170)) ([69188d2](https://github.com/Kajabi/sage-lib/commit/69188d2698ff09a7cf82c00de3496b67a9373a6b))
* **typography:** update --sage-font-family-heading to use Inter ([#2177](https://github.com/Kajabi/sage-lib/issues/2177)) ([62d2c83](https://github.com/Kajabi/sage-lib/commit/62d2c834cd34d70b1a27f7a1a6090e891f7ef821))





## [6.2.31](https://github.com/Kajabi/sage-lib/compare/v6.2.30...v6.2.31) (2026-05-28)


### Bug Fixes

* **popover:** null-guard handlers to prevent unhandled TypeErrors ([7752015](https://github.com/Kajabi/sage-lib/commit/775201544199fbcf67d0c5d920438dd23cf190e5))
* **popover:** null-guard remaining deref sites in handleClick/open/close ([9fcd2cd](https://github.com/Kajabi/sage-lib/commit/9fcd2cd7972a373346871399ffb3f757fee5aa96))
* **popover:** scope handleClick null-guard to the trigger branch only ([cc829c2](https://github.com/Kajabi/sage-lib/commit/cc829c2e2ffa9e3b12e42faddcd13e2bc48f36d8))
* **publish:** use GITHUB_TOKEN for checkout/push, drop unset PAT ([1f7c83a](https://github.com/Kajabi/sage-lib/commit/1f7c83abf8ee252d4e9b2bb056075d8f9fc1d159)), closes [#2191](https://github.com/Kajabi/sage-lib/issues/2191)
* **sage-system:** null-guard DOM lookups across init/event handlers ([95308e1](https://github.com/Kajabi/sage-lib/commit/95308e1a0a4563aab1aaf31e50a61924ee807e01))





## [6.2.30](https://github.com/Kajabi/sage-lib/compare/v6.2.29...v6.2.30) (2026-04-28)

**Note:** Version bump only for package root





## [6.2.29](https://github.com/Kajabi/sage-lib/compare/v6.2.28...v6.2.29) (2026-02-25)

**Note:** Version bump only for package root





## [6.2.28](https://github.com/Kajabi/sage-lib/compare/v6.2.27...v6.2.28) (2026-01-29)

**Note:** Version bump only for package root





## [6.2.27](https://github.com/Kajabi/sage-lib/compare/v6.2.26...v6.2.27) (2026-01-06)

**Note:** Version bump only for package root





## [6.2.26](https://github.com/Kajabi/sage-lib/compare/v6.2.24...v6.2.26) (2025-12-17)

**Note:** Version bump only for package root





## [6.2.25](https://github.com/Kajabi/sage-lib/compare/v6.2.24...v6.2.25) (2025-11-19)

**Note:** Version bump only for package root





## [6.2.24](https://github.com/Kajabi/sage-lib/compare/v6.2.23...v6.2.24) (2025-09-19)


### Bug Fixes

* **sage-modal:** fix scrollable modal height issue on Safari ([#2147](https://github.com/Kajabi/sage-lib/issues/2147)) ([#2148](https://github.com/Kajabi/sage-lib/issues/2148)) ([567f1ed](https://github.com/Kajabi/sage-lib/commit/567f1edf39a89190a91cbcdfaaa7f691ad18b255))





## [6.2.23](https://github.com/Kajabi/sage-lib/compare/v6.2.22...v6.2.23) (2025-09-05)

**Note:** Version bump only for package root





## [6.2.22](https://github.com/Kajabi/sage-lib/compare/v6.2.21...v6.2.22) (2025-08-19)

**Note:** Version bump only for package root





## [6.2.21](https://github.com/Kajabi/sage-lib/compare/v6.2.20...v6.2.21) (2025-07-17)


### Bug Fixes

* **button:** update comment for empty string handling in button component ([9fcff38](https://github.com/Kajabi/sage-lib/commit/9fcff38388baa74bd366a9cd8c822a82d1f09c7f))





## [6.2.20](https://github.com/Kajabi/sage-lib/compare/v6.2.19...v6.2.20) (2025-07-17)

**Note:** Version bump only for package root





## [6.2.19](https://github.com/Kajabi/sage-lib/compare/v6.2.18...v6.2.19) (2025-06-27)


### Bug Fixes

* adjust footer ([ba0888a](https://github.com/Kajabi/sage-lib/commit/ba0888a855bc584244277fe5c569cd3a0e66869f))





## [6.2.18](https://github.com/Kajabi/sage-lib/compare/v6.2.17...v6.2.18) (2025-06-06)

**Note:** Version bump only for package root





## [6.2.17](https://github.com/Kajabi/sage-lib/compare/v6.2.16...v6.2.17) (2025-05-12)


### Bug Fixes

* remove pine core from consumables ([#2114](https://github.com/Kajabi/sage-lib/issues/2114)) ([bc8bd89](https://github.com/Kajabi/sage-lib/commit/bc8bd8957d070ea00d7ff304b3f556a1dfd61b4a))


### Reverts

* Revert "docs: remove link to pine stylesheets from the header" ([f69c458](https://github.com/Kajabi/sage-lib/commit/f69c458f8f65afa7e342875bca99e725b9cc2143))





## [6.2.16](https://github.com/Kajabi/sage-lib/compare/v6.2.15...v6.2.16) (2025-05-09)

**Note:** Version bump only for package root





## [6.2.15](https://github.com/Kajabi/sage-lib/compare/v6.2.14...v6.2.15) (2025-04-25)

**Note:** Version bump only for package root





## [6.2.14](https://github.com/Kajabi/sage-lib/compare/v6.2.13...v6.2.14) (2025-04-11)

**Note:** Version bump only for package root





## [6.2.13](https://github.com/Kajabi/sage-lib/compare/v6.2.12...v6.2.13) (2025-04-07)

**Note:** Version bump only for package root





## [6.2.12](https://github.com/Kajabi/sage-lib/compare/v6.2.11...v6.2.12) (2025-03-27)


### Bug Fixes

* **dropdown:** refactor popper positioning logic ([#2097](https://github.com/Kajabi/sage-lib/issues/2097)) ([71488c2](https://github.com/Kajabi/sage-lib/commit/71488c29d00704d4f1cd1b08ad5372188d8bfff9))





## [6.2.11](https://github.com/Kajabi/sage-lib/compare/v6.2.10...v6.2.11) (2025-03-27)


### Bug Fixes

* **dropdown:** remove unnecessary wrapper div ([#2096](https://github.com/Kajabi/sage-lib/issues/2096)) ([8681bbe](https://github.com/Kajabi/sage-lib/commit/8681bbe13c91c527968b34a34105dc2eb8cc3ffd))





## [6.2.10](https://github.com/Kajabi/sage-lib/compare/v6.2.9...v6.2.10) (2025-03-17)

**Note:** Version bump only for package root





## [6.2.9](https://github.com/Kajabi/sage-lib/compare/v6.2.8...v6.2.9) (2025-02-28)

**Note:** Version bump only for package root





## [6.2.8](https://github.com/Kajabi/sage-lib/compare/v6.2.7...v6.2.8) (2025-02-26)

**Note:** Version bump only for package root





## [6.2.7](https://github.com/Kajabi/sage-lib/compare/v6.2.6...v6.2.7) (2025-02-24)

**Note:** Version bump only for package root





## [6.2.6](https://github.com/Kajabi/sage-lib/compare/v6.2.5...v6.2.6) (2025-02-21)

**Note:** Version bump only for package root





## [6.2.5](https://github.com/Kajabi/sage-lib/compare/v6.2.4...v6.2.5) (2025-02-21)


### Bug Fixes

* title for the docs site links ([2212cd7](https://github.com/Kajabi/sage-lib/commit/2212cd7b9e151ea83b68d4cd085a0a5949db4740))
* update docs/catalog-info.yaml with correct owner ([01f42dd](https://github.com/Kajabi/sage-lib/commit/01f42dd077651e924669f4177d4cea91605f4f06))
* updating catalog-infos and adding workflows ([634b183](https://github.com/Kajabi/sage-lib/commit/634b1835f1b32a86a6c072f020edfd97f56533c6))





## [6.2.4](https://github.com/Kajabi/sage-lib/compare/v6.2.3...v6.2.4) (2025-02-19)


### Bug Fixes

* tooltip visibility issue on ios safari back navigation ([#2068](https://github.com/Kajabi/sage-lib/issues/2068)) ([770a0dc](https://github.com/Kajabi/sage-lib/commit/770a0dca9923b2d609a18e956a1714f03d7a4eeb))





## [6.2.3](https://github.com/Kajabi/sage-lib/compare/v6.2.2...v6.2.3) (2025-02-19)

**Note:** Version bump only for package root





## [6.2.2](https://github.com/Kajabi/sage-lib/compare/v6.2.1...v6.2.2) (2025-02-19)

**Note:** Version bump only for package root





## [6.2.1](https://github.com/Kajabi/sage-lib/compare/v6.2.0...v6.2.1) (2025-02-18)

**Note:** Version bump only for package root





# [6.2.0](https://github.com/Kajabi/sage-lib/compare/v6.1.6...v6.2.0) (2025-02-18)


### Bug Fixes

* make sure main/develop on service identification calls ([5689cab](https://github.com/Kajabi/sage-lib/commit/5689cab8b95c177e06f502e3f73f2eeb18ac463a))
* removing always() calls ([df13095](https://github.com/Kajabi/sage-lib/commit/df13095bdc7b878bbdd7c50dc7479b57458a8d07))


### Features

* adding workflows to report deployment/pr info to GetDX ([520a7fb](https://github.com/Kajabi/sage-lib/commit/520a7fb051f5cd5e3332f283a1f18ebde96b88dc))





## [6.1.6](https://github.com/Kajabi/sage-lib/compare/v6.1.5...v6.1.6) (2025-01-31)

**Note:** Version bump only for package root





## [6.1.5](https://github.com/Kajabi/sage-lib/compare/v6.1.4...v6.1.5) (2025-01-17)


### Features

* adding release notification automation ([5e7f8e9](https://github.com/Kajabi/sage-lib/commit/5e7f8e947771582e7fbd9926318f1a6b1c71907c))





## [6.1.4](https://github.com/Kajabi/sage-lib/compare/v6.1.3...v6.1.4) (2024-12-13)

**Note:** Version bump only for package root





## [6.1.3](https://github.com/Kajabi/sage-lib/compare/v6.1.2...v6.1.3) (2024-11-22)

**Note:** Version bump only for package root





## [6.1.2](https://github.com/Kajabi/sage-lib/compare/v6.1.1...v6.1.2) (2024-11-06)

**Note:** Version bump only for package root





## [6.1.1](https://github.com/Kajabi/sage-lib/compare/v6.1.0...v6.1.1) (2024-11-01)


### Bug Fixes

* add logical properties to components ([#1979](https://github.com/Kajabi/sage-lib/issues/1979)) ([17885ab](https://github.com/Kajabi/sage-lib/commit/17885ab9c4fe4e5e7ad2499855883d03abf400ee))





# [6.1.0](https://github.com/Kajabi/sage-lib/compare/v6.0.0...v6.1.0) (2024-10-22)


### Bug Fixes

* add border to inner cards and panels ([#1996](https://github.com/Kajabi/sage-lib/issues/1996)) ([36c50d9](https://github.com/Kajabi/sage-lib/commit/36c50d9ddcb8c5f1f3677b4ad8108fa7c0c7161b)), closes [#1922](https://github.com/Kajabi/sage-lib/issues/1922) [#1926](https://github.com/Kajabi/sage-lib/issues/1926) [#1930](https://github.com/Kajabi/sage-lib/issues/1930) [#1931](https://github.com/Kajabi/sage-lib/issues/1931) [#1934](https://github.com/Kajabi/sage-lib/issues/1934) [#1935](https://github.com/Kajabi/sage-lib/issues/1935) [#1933](https://github.com/Kajabi/sage-lib/issues/1933) [#1936](https://github.com/Kajabi/sage-lib/issues/1936) [#1944](https://github.com/Kajabi/sage-lib/issues/1944) [#1947](https://github.com/Kajabi/sage-lib/issues/1947) [#1951](https://github.com/Kajabi/sage-lib/issues/1951) [#1952](https://github.com/Kajabi/sage-lib/issues/1952) [#1956](https://github.com/Kajabi/sage-lib/issues/1956) [#1957](https://github.com/Kajabi/sage-lib/issues/1957) [#1960](https://github.com/Kajabi/sage-lib/issues/1960) [#1958](https://github.com/Kajabi/sage-lib/issues/1958) [#1959](https://github.com/Kajabi/sage-lib/issues/1959) [#1965](https://github.com/Kajabi/sage-lib/issues/1965) [#1967](https://github.com/Kajabi/sage-lib/issues/1967) [#1969](https://github.com/Kajabi/sage-lib/issues/1969) [#1970](https://github.com/Kajabi/sage-lib/issues/1970) [#1972](https://github.com/Kajabi/sage-lib/issues/1972) [#1971](https://github.com/Kajabi/sage-lib/issues/1971) [#1973](https://github.com/Kajabi/sage-lib/issues/1973) [#1968](https://github.com/Kajabi/sage-lib/issues/1968) [#1974](https://github.com/Kajabi/sage-lib/issues/1974) [#1975](https://github.com/Kajabi/sage-lib/issues/1975)
* adds focus outline none back to components with focus visible applied ([#2006](https://github.com/Kajabi/sage-lib/issues/2006)) ([b5632c3](https://github.com/Kajabi/sage-lib/commit/b5632c3c19e08d3f72fa63500cd9de9bc7b209bf))
* **rails-icon:** change the schema for icon attribute to string ([ac2eaa5](https://github.com/Kajabi/sage-lib/commit/ac2eaa549ca3ef9d75e7b65ffe4280d5ffcd2f28))
* tooltip custom class (react) ([#2012](https://github.com/Kajabi/sage-lib/issues/2012)) ([2fe5d18](https://github.com/Kajabi/sage-lib/commit/2fe5d18ad886986b9f3dbdc212d96b8e921e3337))


### Features

* **expandablecard:** add new optional key prop ([d9b8036](https://github.com/Kajabi/sage-lib/commit/d9b803616bc5227960d81774996e1ae30d807881))
