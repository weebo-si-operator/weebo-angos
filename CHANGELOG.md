# Changelog
All notable changes to this project will be documented in this file. See [conventional commits](https://www.conventionalcommits.org/) for commit guidelines.

- - -
## [v0.6.1](https://github.com/weebo-si-operator/weebo-angos/compare/3c985db6321314b2cc241e56202b26e2d4601b8d..v0.6.1) - 2026-12-14
#### Bug Fixes
- (**image**) core-runtime of 2026-12-14, glibc findings accepted - ([b7e4d37](https://github.com/weebo-si-operator/weebo-angos/commit/b7e4d375f5d9e8a24df2e72ae0284cfbd54768f8)) - Max Batleforc, Claude Opus 5.5
- (**image**) core-runtime of 2026-12-02 (pam-libs CVE-2026-137898) - ([3c985db](https://github.com/weebo-si-operator/weebo-angos/commit/3c985db6321314b2cc241e56202b26e2d4601b8d)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.6.0](https://github.com/weebo-si-operator/weebo-angos/compare/4ac714c47467ab65bea5d1ade5f3458309eead56..v0.6.0) - 2026-12-07
#### Build system
- ![BREAKING](https://img.shields.io/badge/BREAKING-red) (**deps**) move to weebo-operator-kit v0.38.0 - ([5ca9b50](https://github.com/weebo-si-operator/weebo-angos/commit/5ca9b50839340cd4ddc22ad54efa72ebfc87b7d1)) - Max Batleforc, Claude Opus 5.5
#### Miscellaneous Chores
- (**deps**) weebo-operator-kit v0.34.0 (allow-list patterns per dimension) - ([d536aa1](https://github.com/weebo-si-operator/weebo-angos/commit/d536aa1e324f4d465615a67926dd99c34d92964e)) - Max Batleforc, Claude Fable 5.2
- (**deps**) drop unused dependencies, clear cargo warnings - ([3ca62d3](https://github.com/weebo-si-operator/weebo-angos/commit/3ca62d32c3028476a08f4925672180a7009a9ae5)) - Max Batleforc, Claude Opus 5.5
- (**deps**) weebo-operator-kit v0.33.0 (kube 5, k8s-openapi 0.29) - ([c624f4e](https://github.com/weebo-si-operator/weebo-angos/commit/c624f4ed5e566868368913113eb8f9a0064916eb)) - Max Batleforc, Claude Opus 5.5
- (**deps**) mise upgrade - ([4ac714c](https://github.com/weebo-si-operator/weebo-angos/commit/4ac714c47467ab65bea5d1ade5f3458309eead56)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.5.0](https://github.com/weebo-si-operator/weebo-angos/compare/6c5090362d4009605cb9e5d0d292e5ae20ed9c26..v0.5.0) - 2026-11-14
#### Features
- (**chart**) networkPolicy.kind CiliumNetworkPolicy (kit v0.32.0) - ([a176f04](https://github.com/weebo-si-operator/weebo-angos/commit/a176f040bf7106b9ec670610a2c91d33470e21a3)) - Max Batleforc, Claude Opus 5.5
#### Bug Fixes
- (**image**) core-runtime base with libgcc 16.2.1-3.2 - ([6c50903](https://github.com/weebo-si-operator/weebo-angos/commit/6c5090362d4009605cb9e5d0d292e5ae20ed9c26)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.4.0](https://github.com/weebo-si-operator/weebo-angos/compare/9513232a73a1cf6c72f9346d6b770f8c0a9708f0..v0.4.0) - 2026-11-06
#### Features
- (**vault**) additional mounts in other Vault namespaces (kit v0.29.0) - ([9513232](https://github.com/weebo-si-operator/weebo-angos/commit/9513232a73a1cf6c72f9346d6b770f8c0a9708f0)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.3.5](https://github.com/weebo-si-operator/weebo-angos/compare/28a880d26a959547c836ad43b11bec403f828e48..v0.3.5) - 2026-11-06
#### Continuous Integration
- accept CVE-2026-84243 (glibc of the core runtime) until 2026-12-06 - ([28a880d](https://github.com/weebo-si-operator/weebo-angos/commit/28a880d26a959547c836ad43b11bec403f828e48)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.3.4](https://github.com/weebo-si-operator/weebo-angos/compare/761049d258fe54bfc040d7ad73b435a9041157bf..v0.3.4) - 2026-11-06
#### Miscellaneous Chores
- (**deps**) weebo-operator-kit v0.28.1 - ([761049d](https://github.com/weebo-si-operator/weebo-angos/commit/761049d258fe54bfc040d7ad73b435a9041157bf)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.3.3](https://github.com/batleforc/weebo-angos/compare/c7d853eb8a628a403e918fbd441d45b65bd5a65e..v0.3.3) - 2026-11-06
#### Continuous Integration
- move to the weebo-si-operator GitHub org - ([c7d853e](https://github.com/batleforc/weebo-angos/commit/c7d853eb8a628a403e918fbd441d45b65bd5a65e)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.3.2](https://github.com/weebo-si-operator/weebo-angos/compare/5ab36861ecd816de37526ecf7f72d06027f8e5c4..v0.3.2) - 2026-10-29
#### Bug Fixes
- (**application**) null what left the status, a merge patch keeps it (#23) - ([5ab3686](https://github.com/weebo-si-operator/weebo-angos/commit/5ab36861ecd816de37526ecf7f72d06027f8e5c4)) - Maxime, Claude Opus 5.5

- - -

## [v0.3.1](https://github.com/weebo-si-operator/weebo-angos/compare/581a7b7c5427fcf99c3d043dfcf34d6e69a34281..v0.3.1) - 2026-10-24
#### Bug Fixes
- maintenance and upgrade Jobs get the instance's env and extra volumes (#22) - ([581a7b7](https://github.com/weebo-si-operator/weebo-angos/commit/581a7b7c5427fcf99c3d043dfcf34d6e69a34281)) - Maxime, Claude Opus 5.5

- - -

## [v0.3.0](https://github.com/weebo-si-operator/weebo-angos/compare/1a5cdcbece73202ab3427a7cb5b3ff917c66b9a1..v0.3.0) - 2026-10-22
#### Features
- kit v0.24.0, registries, buckets, issuers and webhooks drawn in the CRD IDE (#21) - ([1a5cdcb](https://github.com/weebo-si-operator/weebo-angos/commit/1a5cdcbece73202ab3427a7cb5b3ff917c66b9a1)) - Maxime, Claude Opus 5.5 (1M context)

- - -

## [v0.2.0](https://github.com/weebo-si-operator/weebo-angos/compare/c1e0587a96c2ab38a73736b11e0136ae52998b43..v0.2.0) - 2026-10-22
#### Features
- kit v0.23.0, the CRD IDE in the docs (#20) - ([c1e0587](https://github.com/weebo-si-operator/weebo-angos/commit/c1e0587a96c2ab38a73736b11e0136ae52998b43)) - Maxime, Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context)

- - -

## [v0.1.6](https://github.com/weebo-si-operator/weebo-angos/compare/89e7941520212a507e2eed0b27c9e2c8f07f6673..v0.1.6) - 2026-10-21
#### Bug Fixes
- weebo-good-practice review: house lints, bounded I/O, typed errors (#19) - ([89e7941](https://github.com/weebo-si-operator/weebo-angos/commit/89e7941520212a507e2eed0b27c9e2c8f07f6673)) - Maxime, Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context)

- - -

## [v0.1.5](https://github.com/weebo-si-operator/weebo-angos/compare/54dccd842bfbaa3f91d011848411e516b26e7cd6..v0.1.5) - 2026-10-21
#### Miscellaneous Chores
- (**kit**) weebo-operator-kit v0.22.1, a cleanup waiting on a rollout retried in 15s (#18) - ([54dccd8](https://github.com/weebo-si-operator/weebo-angos/commit/54dccd842bfbaa3f91d011848411e516b26e7cd6)) - Maxime, Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context)

- - -

## [v0.1.4](https://github.com/weebo-si-operator/weebo-angos/compare/39c6796bdbcfd606bb887d920a9df1fd3ebe6e84..v0.1.4) - 2026-10-19
#### Miscellaneous Chores
- (**kit**) weebo-operator-kit v0.21.0, watches_in_filtered instead of the local touched (#17) - ([39c6796](https://github.com/weebo-si-operator/weebo-angos/commit/39c6796bdbcfd606bb887d920a9df1fd3ebe6e84)) - Maxime, Claude Opus 5.5 (1M context)

- - -

## [v0.1.3](https://github.com/weebo-si-operator/weebo-angos/compare/e839e4c2613b3e3d8abd17a5d254f612d209406d..v0.1.3) - 2026-10-19
#### Refactoring
- (**controller**) one shared watch per kind (kit v0.20.0) (#16) - ([5d98746](https://github.com/weebo-si-operator/weebo-angos/commit/5d98746e38689fbabcb966a999dc59eb42e96ad3)) - Maxime, Claude Opus 5.5 (1M context)
#### Miscellaneous Chores
- (**kit**) weebo-operator-kit v0.20.0, RepeatedDrift off (no remote writes) (#15) - ([e839e4c](https://github.com/weebo-si-operator/weebo-angos/commit/e839e4c2613b3e3d8abd17a5d254f612d209406d)) - Maxime, Claude Opus 5.5 (1M context)

- - -

## [v0.1.2](https://github.com/weebo-si-operator/weebo-angos/compare/c3f50f402a2dea79f0d0d277f994f5fee4129331..v0.1.2) - 2026-10-19
#### Miscellaneous Chores
- (**kit**) weebo-operator-kit v0.19.1, nested CRD fields in the reference (#14) - ([c3f50f4](https://github.com/weebo-si-operator/weebo-angos/commit/c3f50f402a2dea79f0d0d277f994f5fee4129331)) - Maxime, Claude Opus 5.5 (1M context)

- - -

## [v0.1.1](https://github.com/weebo-si-operator/weebo-angos/compare/aa2c02f8f06f1ae3bcc047fa0e2eea07f4351583..v0.1.1) - 2026-10-19
#### Miscellaneous Chores
- (**kit**) weebo-operator-kit v0.18.2, 4 tokio workers by default (#13) - ([aa2c02f](https://github.com/weebo-si-operator/weebo-angos/commit/aa2c02f8f06f1ae3bcc047fa0e2eea07f4351583)) - Maxime, Claude Opus 5.5 (1M context)

- - -

## [v0.1.0](https://github.com/weebo-si-operator/weebo-angos/compare/v0.1.0-alpha.2..v0.1.0) - 2026-10-16
#### Features
- the resource budget measured (task perf), and fewer wake-ups while waiting (#12) - ([efe6cf4](https://github.com/weebo-si-operator/weebo-angos/commit/efe6cf4a3447db5d6c692e75257931030eba8173)) - Maxime, Claude Opus 5.5
- weebo-angos-importer, weebo-si's chart as CRs, and the migration guide (M5) (#11) - ([1dbad7d](https://github.com/weebo-si-operator/weebo-angos/commit/1dbad7d6b4768e398b3ea38674a528ba887558a9)) - Maxime, Claude Opus 5.5
- the operator's metrics and alerts, scaling and monitoring guides (M4d) (#9) - ([eeed8dd](https://github.com/weebo-si-operator/weebo-angos/commit/eeed8dd20837d5d3b73a046c2f10f959676eabb1)) - Maxime, Claude Opus 5.5
- orchestrated Angos upgrades (M4c) (#8) - ([a12cdf6](https://github.com/weebo-si-operator/weebo-angos/commit/a12cdf6f322ff1e6f471f435fe5141a5f696dc9b)) - Maxime, Claude Opus 5.5
- scanner, event and authorization webhooks, client TLS (M4b) (#7) - ([60769e9](https://github.com/weebo-si-operator/weebo-angos/commit/60769e9bd3fc9d629ebadf4ff254c7541e784f4c)) - Maxime, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5
- worker, replicas and Angos's conditional-write probe (M4a) (#6) - ([a9de8fd](https://github.com/weebo-si-operator/weebo-angos/commit/a9de8fd26001e2281eff6e99495d8055f171af21)) - Maxime, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5
#### Bug Fixes
- global.access.admin is granted in every repository too (#10) - ([7a0aafd](https://github.com/weebo-si-operator/weebo-angos/commit/7a0aafdd241eb10e1db658b3612f0edbbb2332f6)) - Maxime, Claude Opus 5.5

- - -

## [v0.1.0-alpha.2](https://github.com/weebo-si-operator/weebo-angos/compare/v0.1.0-alpha.1..v0.1.0-alpha.2) - 2026-10-16
#### Bug Fixes
- an identity's hash and version read at once (#5) - ([a34f119](https://github.com/weebo-si-operator/weebo-angos/commit/a34f119106c4593b9418af4688b98a812c93fbec)) - Maxime, Claude Opus 5.5
#### Miscellaneous Chores
- (**version**) v0.1.0-alpha.2 - ([f61e691](https://github.com/weebo-si-operator/weebo-angos/commit/f61e6914fdf67d7583a98487b5e8830a3afe2319)) - Max Batleforc

- - -

## [v0.1.0-alpha.1](https://github.com/weebo-si-operator/weebo-angos/compare/39871bdef90275e4fbd30da07f14cbc1b4864b7b..v0.1.0-alpha.1) - 2026-10-16
#### Features
- (**domain**) Angos 1.12.3 configuration model, layers and validation (M0) - ([4ea4485](https://github.com/weebo-si-operator/weebo-angos/commit/4ea4485fdb5d2c4ecde49af470e9e0a7ca109c19)) - Max Batleforc, Claude Opus 5.5
- AngosIdentity, AngosMaintenance and the prune lock (M3) (#4) - ([a826043](https://github.com/weebo-si-operator/weebo-angos/commit/a826043418917384e1c9656b88be940803dbb381)) - Maxime, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5
- AngosRepository, access vocabulary, CEL on Angos's engine (M2) (#3) - ([d8deeb1](https://github.com/weebo-si-operator/weebo-angos/commit/d8deeb18108a2130e7571297e8d044414da6b0e9)) - Maxime, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5
- instance admission, disruptive-update gate, live S3/TLS/kube-auth e2e (M1 leftovers) (#2) - ([abc48a0](https://github.com/weebo-si-operator/weebo-angos/commit/abc48a04a2754fb37ffa64efd795dca19620c350)) - Maxime, Claude Opus 5.5
- AngosLocalInstance runs Angos (M1) (#1) - ([24aeceb](https://github.com/weebo-si-operator/weebo-angos/commit/24aeceb3db89ec6e2a6015a2e1041a6f895d4494)) - Maxime, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5
- local instances only, Angos reason codes, chart rules (M0) - ([b2ac1e9](https://github.com/weebo-si-operator/weebo-angos/commit/b2ac1e97916fb4aafe88f2bca46456d5d48a6afe)) - Max Batleforc, Claude Opus 5.5
#### Documentation
- Fumadocs site on @weebo/operator-docs (install guide, generated CRD and operator reference) - ([a5dd6d1](https://github.com/weebo-si-operator/weebo-angos/commit/a5dd6d1639961db191375389fccd3eb20bfbffbd)) - Max Batleforc, Claude Opus 5.5
#### Continuous Integration
- kind e2e (smoke, CRD name rule, leader failover) gating publish - ([5847eee](https://github.com/weebo-si-operator/weebo-angos/commit/5847eee1cf13a3d9e9eb5cd72c6b7fdb133ea66d)) - Max Batleforc, Claude Opus 5.5
#### Miscellaneous Chores
- (**version**) v0.1.0-alpha.1 - ([32e2810](https://github.com/weebo-si-operator/weebo-angos/commit/32e28100d2d4a800cfe6ae6cade8c6f8c20bae49)) - Max Batleforc
- kit v0.17.0, Apache-2.0 license, cog.toml and mise.lock - ([e72007e](https://github.com/weebo-si-operator/weebo-angos/commit/e72007e3a46f21b327537fbb922153ca8cfa9fbb)) - Max Batleforc, Claude Opus 5.5
- generated from weebo-operator-kit templates/operator (v0.16.0, product Angos) - ([39871bd](https://github.com/weebo-si-operator/weebo-angos/commit/39871bdef90275e4fbd30da07f14cbc1b4864b7b)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.1.0-alpha.2](https://github.com/weebo-si-operator/weebo-angos/compare/v0.1.0-alpha.1..v0.1.0-alpha.2) - 2026-10-16
#### Bug Fixes
- an identity's hash and version read at once (#5) - ([a34f119](https://github.com/weebo-si-operator/weebo-angos/commit/a34f119106c4593b9418af4688b98a812c93fbec)) - Maxime, Claude Opus 5.5

- - -

## [v0.1.0-alpha.1](https://github.com/weebo-si-operator/weebo-angos/compare/39871bdef90275e4fbd30da07f14cbc1b4864b7b..v0.1.0-alpha.1) - 2026-10-16
#### Features
- (**domain**) Angos 1.12.3 configuration model, layers and validation (M0) - ([4ea4485](https://github.com/weebo-si-operator/weebo-angos/commit/4ea4485fdb5d2c4ecde49af470e9e0a7ca109c19)) - Max Batleforc, Claude Opus 5.5
- AngosIdentity, AngosMaintenance and the prune lock (M3) (#4) - ([a826043](https://github.com/weebo-si-operator/weebo-angos/commit/a826043418917384e1c9656b88be940803dbb381)) - Maxime, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5
- AngosRepository, access vocabulary, CEL on Angos's engine (M2) (#3) - ([d8deeb1](https://github.com/weebo-si-operator/weebo-angos/commit/d8deeb18108a2130e7571297e8d044414da6b0e9)) - Maxime, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5
- instance admission, disruptive-update gate, live S3/TLS/kube-auth e2e (M1 leftovers) (#2) - ([abc48a0](https://github.com/weebo-si-operator/weebo-angos/commit/abc48a04a2754fb37ffa64efd795dca19620c350)) - Maxime, Claude Opus 5.5
- AngosLocalInstance runs Angos (M1) (#1) - ([24aeceb](https://github.com/weebo-si-operator/weebo-angos/commit/24aeceb3db89ec6e2a6015a2e1041a6f895d4494)) - Maxime, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5
- local instances only, Angos reason codes, chart rules (M0) - ([b2ac1e9](https://github.com/weebo-si-operator/weebo-angos/commit/b2ac1e97916fb4aafe88f2bca46456d5d48a6afe)) - Max Batleforc, Claude Opus 5.5
#### Documentation
- Fumadocs site on @weebo/operator-docs (install guide, generated CRD and operator reference) - ([a5dd6d1](https://github.com/weebo-si-operator/weebo-angos/commit/a5dd6d1639961db191375389fccd3eb20bfbffbd)) - Max Batleforc, Claude Opus 5.5
#### Continuous Integration
- kind e2e (smoke, CRD name rule, leader failover) gating publish - ([5847eee](https://github.com/weebo-si-operator/weebo-angos/commit/5847eee1cf13a3d9e9eb5cd72c6b7fdb133ea66d)) - Max Batleforc, Claude Opus 5.5
#### Miscellaneous Chores
- (**version**) v0.1.0-alpha.1 - ([32e2810](https://github.com/weebo-si-operator/weebo-angos/commit/32e28100d2d4a800cfe6ae6cade8c6f8c20bae49)) - Max Batleforc
- kit v0.17.0, Apache-2.0 license, cog.toml and mise.lock - ([e72007e](https://github.com/weebo-si-operator/weebo-angos/commit/e72007e3a46f21b327537fbb922153ca8cfa9fbb)) - Max Batleforc, Claude Opus 5.5
- generated from weebo-operator-kit templates/operator (v0.16.0, product Angos) - ([39871bd](https://github.com/weebo-si-operator/weebo-angos/commit/39871bdef90275e4fbd30da07f14cbc1b4864b7b)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.1.0-alpha.1](https://github.com/weebo-si-operator/weebo-angos/compare/39871bdef90275e4fbd30da07f14cbc1b4864b7b..v0.1.0-alpha.1) - 2026-10-16
#### Features
- (**domain**) Angos 1.12.3 configuration model, layers and validation (M0) - ([4ea4485](https://github.com/weebo-si-operator/weebo-angos/commit/4ea4485fdb5d2c4ecde49af470e9e0a7ca109c19)) - Max Batleforc, Claude Opus 5.5
- AngosIdentity, AngosMaintenance and the prune lock (M3) (#4) - ([a826043](https://github.com/weebo-si-operator/weebo-angos/commit/a826043418917384e1c9656b88be940803dbb381)) - Maxime, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5
- AngosRepository, access vocabulary, CEL on Angos's engine (M2) (#3) - ([d8deeb1](https://github.com/weebo-si-operator/weebo-angos/commit/d8deeb18108a2130e7571297e8d044414da6b0e9)) - Maxime, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5
- instance admission, disruptive-update gate, live S3/TLS/kube-auth e2e (M1 leftovers) (#2) - ([abc48a0](https://github.com/weebo-si-operator/weebo-angos/commit/abc48a04a2754fb37ffa64efd795dca19620c350)) - Maxime, Claude Opus 5.5
- AngosLocalInstance runs Angos (M1) (#1) - ([24aeceb](https://github.com/weebo-si-operator/weebo-angos/commit/24aeceb3db89ec6e2a6015a2e1041a6f895d4494)) - Maxime, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5, Claude Opus 5.5
- local instances only, Angos reason codes, chart rules (M0) - ([b2ac1e9](https://github.com/weebo-si-operator/weebo-angos/commit/b2ac1e97916fb4aafe88f2bca46456d5d48a6afe)) - Max Batleforc, Claude Opus 5.5
#### Documentation
- Fumadocs site on @weebo/operator-docs (install guide, generated CRD and operator reference) - ([a5dd6d1](https://github.com/weebo-si-operator/weebo-angos/commit/a5dd6d1639961db191375389fccd3eb20bfbffbd)) - Max Batleforc, Claude Opus 5.5
#### Continuous Integration
- kind e2e (smoke, CRD name rule, leader failover) gating publish - ([5847eee](https://github.com/weebo-si-operator/weebo-angos/commit/5847eee1cf13a3d9e9eb5cd72c6b7fdb133ea66d)) - Max Batleforc, Claude Opus 5.5
#### Miscellaneous Chores
- kit v0.17.0, Apache-2.0 license, cog.toml and mise.lock - ([e72007e](https://github.com/weebo-si-operator/weebo-angos/commit/e72007e3a46f21b327537fbb922153ca8cfa9fbb)) - Max Batleforc, Claude Opus 5.5
- generated from weebo-operator-kit templates/operator (v0.16.0, product Angos) - ([39871bd](https://github.com/weebo-si-operator/weebo-angos/commit/39871bdef90275e4fbd30da07f14cbc1b4864b7b)) - Max Batleforc, Claude Opus 5.5

- - -

Changelog generated by [cocogitto](https://github.com/cocogitto/cocogitto).
