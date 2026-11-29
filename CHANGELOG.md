# Changelog

## [0.5.9](https://github.com/pandaa880/tee-income-oracle/compare/v0.5.8...v0.5.9) (2026-11-29)


### Bug Fixes

* **web:** retitle the landing as every loan checked against the borrower's bank ([#92](https://github.com/pandaa880/tee-income-oracle/issues/92)) ([b2bc4de](https://github.com/pandaa880/tee-income-oracle/commit/b2bc4de443caad555a943247fe2fe56c5276abb6))

## [0.5.8](https://github.com/pandaa880/tee-income-oracle/compare/v0.5.7...v0.5.8) (2026-11-20)


### Bug Fixes

* **web:** pin the relayer key and the loan readback slot ([#89](https://github.com/pandaa880/tee-income-oracle/issues/89)) ([09dbb06](https://github.com/pandaa880/tee-income-oracle/commit/09dbb06c0dbb3bf0e993fc4679b4ba5f5c90c76f))
* **web:** point verify examples at the active build ([#88](https://github.com/pandaa880/tee-income-oracle/issues/88)) ([0b76280](https://github.com/pandaa880/tee-income-oracle/commit/0b762805935adb15e0610bee4aaad85812edbb30))

## [0.5.7](https://github.com/pandaa880/tee-income-oracle/compare/v0.5.6...v0.5.7) (2026-11-18)


### Bug Fixes

* **deploy:** register devnet enclave measurement 3 ([#85](https://github.com/pandaa880/tee-income-oracle/issues/85)) ([4874103](https://github.com/pandaa880/tee-income-oracle/commit/48741030fa0ebe9dd913ac83f4a758e5c5c4e931))
* **ops:** mention the repo owner when the devnet monitor turns FAIL ([#84](https://github.com/pandaa880/tee-income-oracle/issues/84)) ([546e876](https://github.com/pandaa880/tee-income-oracle/commit/546e876b65d6bc56fd2e21a9912624eb88e23e85))

## [0.5.6](https://github.com/pandaa880/tee-income-oracle/compare/v0.5.5...v0.5.6) (2026-11-11)


### Features

* **web:** add the bad-loan simulation and example rules to the landing ([#81](https://github.com/pandaa880/tee-income-oracle/issues/81)) ([02084ed](https://github.com/pandaa880/tee-income-oracle/commit/02084edc8d0e90fd55e915a03e51496849553f78))
* **web:** rebuild the landing as one argument, proof-of-reserves for loan books ([#80](https://github.com/pandaa880/tee-income-oracle/issues/80)) ([a55495b](https://github.com/pandaa880/tee-income-oracle/commit/a55495b2d861449399bd599eea214d604883ee2e))

## [0.5.5](https://github.com/pandaa880/tee-income-oracle/compare/v0.5.4...v0.5.5) (2026-10-28)


### Bug Fixes

* **gateway:** pin loan attestations to each pool's seeds, harden the relayer ([#73](https://github.com/pandaa880/tee-income-oracle/issues/73)) ([d40464f](https://github.com/pandaa880/tee-income-oracle/commit/d40464f6f0d94817e7bbc127721ef2463b12f40c))
* **programs:** pin enclave_entry to its registry PDA ([#69](https://github.com/pandaa880/tee-income-oracle/issues/69)) ([75f6fcb](https://github.com/pandaa880/tee-income-oracle/commit/75f6fcba4dc1296583f8d8b0572a79cf96e3d574))
* **verifier:** mark a tier expired from its expiry second on ([#70](https://github.com/pandaa880/tee-income-oracle/issues/70)) ([ed9e90a](https://github.com/pandaa880/tee-income-oracle/commit/ed9e90a007b384dc968989b0c8de265cd0b937c5))
* **web:** derive sas_signer, read the pool's attestation, expire at the expiry second ([#71](https://github.com/pandaa880/tee-income-oracle/issues/71)) ([d99bd9a](https://github.com/pandaa880/tee-income-oracle/commit/d99bd9a6321e3a487229e719745c1d8d8d0f0444))

## [0.5.4](https://github.com/pandaa880/tee-income-oracle/compare/v0.5.3...v0.5.4) (2026-10-27)


### Chores

* release 0.5.4 ([#66](https://github.com/pandaa880/tee-income-oracle/issues/66)) ([a584fee](https://github.com/pandaa880/tee-income-oracle/commit/a584fee2d0a39d44576168d54273ee6da0e0a1cb))

## [0.5.3](https://github.com/pandaa880/tee-income-oracle/compare/v0.5.2...v0.5.3) (2026-10-25)


### Bug Fixes

* **ops:** keep the Oyster wallet and job id out of public tests, logs and reports ([#60](https://github.com/pandaa880/tee-income-oracle/issues/60)) ([dee71b1](https://github.com/pandaa880/tee-income-oracle/commit/dee71b1ee726dc2eee632ea020e11d9ea02d96a4))

## [0.5.2](https://github.com/pandaa880/tee-income-oracle/compare/v0.5.1...v0.5.2) (2026-10-25)


### Features

* **ops:** add --keep-active to enclave:rotate ([#56](https://github.com/pandaa880/tee-income-oracle/issues/56)) ([bc41594](https://github.com/pandaa880/tee-income-oracle/commit/bc415943dac05c3c0fc57701e49c8f303c39a9ba))
* **ops:** add devnet health monitor and scheduled workflow ([#57](https://github.com/pandaa880/tee-income-oracle/issues/57)) ([11b0dce](https://github.com/pandaa880/tee-income-oracle/commit/11b0dce712045e5325406054bd6cbde0479478d6))


### Bug Fixes

* **web:** define process.env.NODE_ENV for the dev server ([#54](https://github.com/pandaa880/tee-income-oracle/issues/54)) ([86ac7f3](https://github.com/pandaa880/tee-income-oracle/commit/86ac7f300dcad56e50705fa96efb4cbcd79a9adf))

## [0.5.1](https://github.com/pandaa880/tee-income-oracle/compare/v0.5.0...v0.5.1) (2026-10-12)


### Features

* **web:** add the verify page ([#47](https://github.com/pandaa880/tee-income-oracle/issues/47)) ([359bf1f](https://github.com/pandaa880/tee-income-oracle/commit/359bf1f807a26a848d033fa583f945d048589039))
* **web:** example wallets on the verify page, Verify links in the book ([#51](https://github.com/pandaa880/tee-income-oracle/issues/51)) ([529928d](https://github.com/pandaa880/tee-income-oracle/commit/529928da547bdcd80e3c15a22470c0bf0153e69d))


### Bug Fixes

* **web:** lay out the landing per the v22 design review ([#50](https://github.com/pandaa880/tee-income-oracle/issues/50)) ([580e67b](https://github.com/pandaa880/tee-income-oracle/commit/580e67bee3036ff2866d347e42e3e28f9fc13261))
* **web:** match the header and status strip to home v22 ([#49](https://github.com/pandaa880/tee-income-oracle/issues/49)) ([20af3b1](https://github.com/pandaa880/tee-income-oracle/commit/20af3b19d644bd6c517b5bead199a18621fb3c58))

## [0.5.0](https://github.com/pandaa880/tee-income-oracle/compare/v0.4.0...v0.5.0) (2026-10-12)


### Features

* **web:** add the loan book page ([#43](https://github.com/pandaa880/tee-income-oracle/issues/43)) ([31ef71e](https://github.com/pandaa880/tee-income-oracle/commit/31ef71e34b1ed82d899202ae1a4ffb8bf8e06137))

## [0.4.0](https://github.com/pandaa880/tee-income-oracle/compare/v0.3.0...v0.4.0) (2026-10-12)


### Features

* **gateway,ops:** sponsor loan transactions and add a second demo pool ([#34](https://github.com/pandaa880/tee-income-oracle/issues/34)) ([8f94594](https://github.com/pandaa880/tee-income-oracle/commit/8f945942a0aa1e3e99176c9feb200e1d017ebab3))
* **ui:** add the @tio/ui package (tokens, primitives, patterns) ([#36](https://github.com/pandaa880/tee-income-oracle/issues/36)) ([4ba94ed](https://github.com/pandaa880/tee-income-oracle/commit/4ba94edb76141c5b33b764adf5a5616fd259e59a))
* **verifier:** add the @tio/verifier library and tio-verify CLI ([#41](https://github.com/pandaa880/tee-income-oracle/issues/41)) ([e2d2971](https://github.com/pandaa880/tee-income-oracle/commit/e2d2971ffc7ce30ba9eca0d86888949e9ed69503))
* **web:** add the borrow-flow logic layer (gateway stream, relay, chain checks) ([#38](https://github.com/pandaa880/tee-income-oracle/issues/38)) ([2df24c2](https://github.com/pandaa880/tee-income-oracle/commit/2df24c26c5088e3fc3920762ad3384464825ad60))
* **web:** add the landing, borrow flow and loan pages ([#39](https://github.com/pandaa880/tee-income-oracle/issues/39)) ([8d0e6b3](https://github.com/pandaa880/tee-income-oracle/commit/8d0e6b34aaeb8b4e2cf69ab296719a2e181ca305))
* **web:** scaffold the Vite app on @tio/ui with Vercel config ([#37](https://github.com/pandaa880/tee-income-oracle/issues/37)) ([86390cc](https://github.com/pandaa880/tee-income-oracle/commit/86390cc3130fbb73552a3df5b11ed8452dd00945))


### Bug Fixes

* **web:** keep a verified borrow or repay on screen ([#40](https://github.com/pandaa880/tee-income-oracle/issues/40)) ([c138baa](https://github.com/pandaa880/tee-income-oracle/commit/c138baa20da49d3908127abf8827b06dffea6925))

## [0.3.0](https://github.com/pandaa880/tee-income-oracle/compare/v0.2.0...v0.3.0) (2026-10-08)


### Features

* **demo-pool:** add attestation-gated lending pool ([#24](https://github.com/pandaa880/tee-income-oracle/issues/24)) ([5628f23](https://github.com/pandaa880/tee-income-oracle/commit/5628f2357f1df791ac307b38bb90bab9356bb319))
* deploy to devnet with the enclave on Oyster and a gateway-only bank token ([#32](https://github.com/pandaa880/tee-income-oracle/issues/32)) ([19001b2](https://github.com/pandaa880/tee-income-oracle/commit/19001b24806272ded7af2fac4e83ba49a0f0f2ac))
* **enclave:** add enclave HTTP server around tio-core ([#25](https://github.com/pandaa880/tee-income-oracle/issues/25)) ([2407c88](https://github.com/pandaa880/tee-income-oracle/commit/2407c887d375a9a3d64fc7c74bb1fb3e13b106af))
* **gateway:** add session orchestrator and attestation relayer ([#28](https://github.com/pandaa880/tee-income-oracle/issues/28)) ([ac37998](https://github.com/pandaa880/tee-income-oracle/commit/ac37998eb2c2d129e9437e4b8cda0ea66e5d6038))
* **ops:** add oracle init, demo pool, enclave rotation and devnet e2e scripts ([#30](https://github.com/pandaa880/tee-income-oracle/issues/30)) ([5fe2324](https://github.com/pandaa880/tee-income-oracle/commit/5fe2324a6016b2ea0dd34455a860d30bf1819dd7))
* **ops:** add SAS credential and schema setup script ([#20](https://github.com/pandaa880/tee-income-oracle/issues/20)) ([c57de0f](https://github.com/pandaa880/tee-income-oracle/commit/c57de0f54e231ed2ecfa11fdfa421e43f515f910))
* **oracle:** add enclave registry ([#22](https://github.com/pandaa880/tee-income-oracle/issues/22)) ([d69d478](https://github.com/pandaa880/tee-income-oracle/commit/d69d47850447ea2661c8d53916857b0e81b2b4eb))
* **oracle:** add submit_attestation with secp256k1 precompile check and SAS write ([#23](https://github.com/pandaa880/tee-income-oracle/issues/23)) ([2f98baf](https://github.com/pandaa880/tee-income-oracle/commit/2f98baf6f5525df48fea8748239aa8ca5fec57b8))
* **sandbox-bank:** add live mock FIP + AA HTTP service ([#27](https://github.com/pandaa880/tee-income-oracle/issues/27)) ([8364adc](https://github.com/pandaa880/tee-income-oracle/commit/8364adc00d9fbe539a5de2e3b51a128da8199901))


### Bug Fixes

* **gateway:** re-check the registry entry per submit, enforce erasable syntax ([#29](https://github.com/pandaa880/tee-income-oracle/issues/29)) ([7db501f](https://github.com/pandaa880/tee-income-oracle/commit/7db501f766cb7c27450312ffa592482e99071ae7))

## [0.2.0](https://github.com/pandaa880/tee-income-oracle/compare/v0.1.0...v0.2.0) (2026-10-04)


### ⚠ BREAKING CHANGES

* policy v1 is rejected; the default policy_hash changed, so consumers must re-pin it.

### Features

* add scoring policy v2 ([#15](https://github.com/pandaa880/tee-income-oracle/issues/15)) ([9e5deb0](https://github.com/pandaa880/tee-income-oracle/commit/9e5deb05f840227101466498b01192e146fe92e5))
* **tio-core:** add classification, features and tiering ([#17](https://github.com/pandaa880/tee-income-oracle/issues/17)) ([63b496b](https://github.com/pandaa880/tee-income-oracle/commit/63b496b1e73ab6ae9fca30c9ad3eea7fcd02f125))
* **tio-core:** add evaluate pipeline and attestation payload ([#18](https://github.com/pandaa880/tee-income-oracle/issues/18)) ([b534a2f](https://github.com/pandaa880/tee-income-oracle/commit/b534a2fe7510ed4ee28adecf32a1117c3604b12e))
* **tio-core:** add paise money parser ([#12](https://github.com/pandaa880/tee-income-oracle/issues/12)) ([7d432c5](https://github.com/pandaa880/tee-income-oracle/commit/7d432c55d42a95038a54f543054e9e5a970a084b))
* **tio-core:** parse DEPOSIT FI data ([#14](https://github.com/pandaa880/tee-income-oracle/issues/14)) ([c580f92](https://github.com/pandaa880/tee-income-oracle/commit/c580f92d6aa44bcf17e968cf06211a5dc2aaf9d4))


### Bug Fixes

* **tio-core:** reject policies with unreachable tiers ([#16](https://github.com/pandaa880/tee-income-oracle/issues/16)) ([7f5b6f1](https://github.com/pandaa880/tee-income-oracle/commit/7f5b6f13305f18b9338ef40579549fccb3da590d))

## 0.1.0 (2026-09-29)


### Features

* **sandbox-bank:** add test-vector generator with Rust cross-check ([#9](https://github.com/pandaa880/tee-income-oracle/issues/9)) ([8a9c178](https://github.com/pandaa880/tee-income-oracle/commit/8a9c178db40d81ee512f15279d683662104096b1))
* **tio-core:** add Curve25519 key exchange and AES-GCM decryption ([#6](https://github.com/pandaa880/tee-income-oracle/issues/6)) ([2f98a14](https://github.com/pandaa880/tee-income-oracle/commit/2f98a14cbc6fd86db687af6478541aced64aaab4))
* **tio-core:** add RS256/RS512 JWS verify and FIU signing ([#8](https://github.com/pandaa880/tee-income-oracle/issues/8)) ([29cc16f](https://github.com/pandaa880/tee-income-oracle/commit/29cc16f3c79e099c53f57280010ab8924e884558))
