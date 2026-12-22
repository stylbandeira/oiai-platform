# Changelog — API

Todas as alterações relevantes da API são registradas neste arquivo.

## [3.5.0](https://github.com/stylbandeira/oiai-platform/compare/api-v3.4.3...api-v3.5.0) (2026-12-22)


### Features

* add link sending invoice ([2c34fa1](https://github.com/stylbandeira/oiai-platform/commit/2c34fa1ec5ceb96295127ad425605c8377f493de))

## [3.4.3](https://github.com/stylbandeira/oiai-platform/compare/api-v3.4.2...api-v3.4.3) (2026-11-09)


### Bug Fixes

* don't allow product data search to overwrite normalization decis… ([94bebd2](https://github.com/stylbandeira/oiai-platform/commit/94bebd2a6afafaf4713e73f4924640568df5ba44))
* don't allow product data search to overwrite normalization decisions ([b3ab880](https://github.com/stylbandeira/oiai-platform/commit/b3ab880b16e62d329a80fdc0a0594f82cd8b518b))

## [3.4.2](https://github.com/stylbandeira/oiai-platform/compare/api-v3.4.1...api-v3.4.2) (2026-11-06)


### Bug Fixes

* OSCBR integration correction ([0af9717](https://github.com/stylbandeira/oiai-platform/commit/0af9717dc4b961aff635cd25704746f90dd122bf))
* OSCBR integration correction ([df56cbc](https://github.com/stylbandeira/oiai-platform/commit/df56cbc551e5648c94b12c536415867ea733027d))

## [3.4.1](https://github.com/stylbandeira/oiai-platform/compare/api-v3.4.0...api-v3.4.1) (2026-11-06)


### Bug Fixes

* define environment on env ([2dba9d3](https://github.com/stylbandeira/oiai-platform/commit/2dba9d35ba60d4a67bd15d411b57ebfb4815fd59))
* define environment on env ([632489b](https://github.com/stylbandeira/oiai-platform/commit/632489be495ae0ee6927e16bed50058b92bf609d))

## [3.4.0](https://github.com/stylbandeira/oiai-platform/compare/api-v3.3.0...api-v3.4.0) (2026-11-06)


### Features

* create buras project for observability and telemetry ([42803ea](https://github.com/stylbandeira/oiai-platform/commit/42803ea6ff3f987a9fdae6d88233f2efa8d18112))
* show buras observability data on oiai-admin ([2cbca67](https://github.com/stylbandeira/oiai-platform/commit/2cbca673852e45f69e60110f02ae55a826e25559))

## [3.3.0](https://github.com/stylbandeira/oiai-platform/compare/api-v3.2.0...api-v3.3.0) (2026-11-03)


### Features

* create external call telemetry service and set it on OSCBR Data Provider ([0853de9](https://github.com/stylbandeira/oiai-platform/commit/0853de91d639b391dfb247abbab013a74c9ee9b5))


### Bug Fixes

* PINT corrections ([b3598f8](https://github.com/stylbandeira/oiai-platform/commit/b3598f8060ee50732414af7e62b1104e40d65093))
* PINT corrections ([2145f55](https://github.com/stylbandeira/oiai-platform/commit/2145f55216e49b6c984a71b851740bd787427581))
* PINT corrections ([837191c](https://github.com/stylbandeira/oiai-platform/commit/837191c24c15d9a9de294f3142759c0cb7918fea))
* PINT corrections ([327737e](https://github.com/stylbandeira/oiai-platform/commit/327737e771960b1aa85f7357cba78e70ed79589b))


### Tests

* texts external call telemetry ([47b429d](https://github.com/stylbandeira/oiai-platform/commit/47b429d39b63d729697aca6281c6b5ceecebc0f6))

## [3.2.0](https://github.com/stylbandeira/oiai-platform/compare/api-v3.1.3...api-v3.2.0) (2026-10-22)


### Features

* centers and adjusts users permissions ([d25d9db](https://github.com/stylbandeira/oiai-platform/commit/d25d9db6112a5a8706f3fb1471d4381049606e54))
* implements auth on product operations ([34f5976](https://github.com/stylbandeira/oiai-platform/commit/34f5976f3ac3b6cd19503e8abe54abb842ec4ca0))


### Bug Fixes

* Pint corrections ([b2dc2fa](https://github.com/stylbandeira/oiai-platform/commit/b2dc2faef3f8213433c0c959fbb9edfeedf5439f))

## [3.1.3](https://github.com/stylbandeira/oiai-platform/compare/api-v3.1.2...api-v3.1.3) (2026-10-22)


### Bug Fixes

* remove random collision ([b0651dd](https://github.com/stylbandeira/oiai-platform/commit/b0651dd7b59d9c9b30d6ee888e7b9de5464ca217))
* remove random collision ([f71b7f4](https://github.com/stylbandeira/oiai-platform/commit/f71b7f436b134e1e5e125988fc66cdcb733e73ce))

## [3.1.2](https://github.com/stylbandeira/oiai-platform/compare/api-v3.1.1...api-v3.1.2) (2026-10-22)


### Maintenance

* allow ProductDataSearchJob only on production ([988f7a8](https://github.com/stylbandeira/oiai-platform/commit/988f7a80b99939fcaf3c20aa371bdf2510027d57))
* allow ProductDataSearchJob only on production ([23111ad](https://github.com/stylbandeira/oiai-platform/commit/23111ad9f0bf90b03e2ded0d176e2d520a4c2bfe))

## [3.1.1](https://github.com/stylbandeira/oiai-platform/compare/api-v3.1.0...api-v3.1.1) (2026-10-22)


### Bug Fixes

* correct lack of ownership validation on endpoints ([b55917d](https://github.com/stylbandeira/oiai-platform/commit/b55917d45f22641aa585043b984a50a244ea5673))
* PHPStan corrections ([480c543](https://github.com/stylbandeira/oiai-platform/commit/480c5432b9bc5bec4ee689a159eafe6b6191a8cb))
* validated field on product is now not allowed to other users ([6126ec2](https://github.com/stylbandeira/oiai-platform/commit/6126ec24eb5c7b68a985228a73e8c6fbbc033e57))


### Refactoring

* **api:** adjusts on mark notifications as readed ([ae71e84](https://github.com/stylbandeira/oiai-platform/commit/ae71e8477b0f05918da2b4463792dc9ddad68615))
* **api:** prevent user enumeration ([691f25d](https://github.com/stylbandeira/oiai-platform/commit/691f25d56f182484f572d4843817bfd82648dcda))
* **web,api:** remove not used buttons and routes ([dbf01dd](https://github.com/stylbandeira/oiai-platform/commit/dbf01dd77073bb9f84b59043edff92079c4d05f8))


### Tests

* adjusts tests to new ownership validation ([610bcfc](https://github.com/stylbandeira/oiai-platform/commit/610bcfc863b50e63f6828fbe8af1f1420b3edec9))
* create security regression test ([029ca75](https://github.com/stylbandeira/oiai-platform/commit/029ca7526b747b319b8eeda3519508f8736e9f19))


### Build

* remove ngrok and serveo wildcards ([8398d09](https://github.com/stylbandeira/oiai-platform/commit/8398d09619819c6b6e3196b06a3a5c83f839fe15))


### Maintenance

* **api:** implements rate limit on sensible endpoints ([6d71ffc](https://github.com/stylbandeira/oiai-platform/commit/6d71ffc47ab78a8e980264313ca0e202e4909a41))
* configure https and secure cookies ([7f189ec](https://github.com/stylbandeira/oiai-platform/commit/7f189ec9cb6cb8ffde171c3874165d021a7ebadf))
* create auth log for audition ([3d01e2e](https://github.com/stylbandeira/oiai-platform/commit/3d01e2eb232c26829421e7e12202d20fd4eae8c2))
* create private beta approval and logging ([5473ba1](https://github.com/stylbandeira/oiai-platform/commit/5473ba11bd7de9e85ea4813e99e5112d243b6273))
* harden production secutiry ([9b7cc75](https://github.com/stylbandeira/oiai-platform/commit/9b7cc75f6ecd9a0a1ffb5334f5d36faae5782b94))
* production security hardening ([ca0df0e](https://github.com/stylbandeira/oiai-platform/commit/ca0df0e2f08a84450f8ed3a864939a76a83c9bde))
* remove password from archives ([7495d48](https://github.com/stylbandeira/oiai-platform/commit/7495d4805d4b4cdfc85ea71063d6a78c92dffcc6))

## [3.1.0](https://github.com/stylbandeira/oiai-platform/compare/api-v3.0.0...api-v3.1.0) (2026-10-22)


### Features

* product normalization with admin ([bb1a38d](https://github.com/stylbandeira/oiai-platform/commit/bb1a38d7c4856bb8cce7af95dff1d68d00491022))


### CI

* adjusts ci version and docs new flow ([e092a2b](https://github.com/stylbandeira/oiai-platform/commit/e092a2b1e8087d31bd5c8be6b423e94e91b1bbc9))
* adjusts ci version and docs new flow ([ccd1c2e](https://github.com/stylbandeira/oiai-platform/commit/ccd1c2e6a9cbe2e2b2f1eb3520001f2891c702d3))

## [3.0.0](https://github.com/stylbandeira/oiai-platform/compare/api-v2.1.1...api-v3.0.0) (2026-10-14)

### ⚠ BREAKING CHANGES

* Sugestões de normalização enviadas por clientes agora aguardam aprovação administrativa.

### Features

* **api:** adicionar revisão administrativa de normalizações e identidade de produto por mercado ([692e85d](https://github.com/stylbandeira/oiai-platform/commit/692e85de3d1545114fc5b3873923459d44abc105))

### Maintenance

* documentar estratégia de rollback ([f49076d](https://github.com/stylbandeira/oiai-platform/commit/f49076d9eb6bf01490d3e0e2a9e8e1f5725e6829))

## [2.1.1](https://github.com/stylbandeira/oiai-platform/compare/api-v2.1.0...api-v2.1.1) (2026-10-13)


### Bug Fixes

* correct refreshdatabase ([e25379d](https://github.com/stylbandeira/oiai-platform/commit/e25379d7953a26f7a84b479eb67cbc87979b59aa))
* correct refreshdatabase ([f2b5389](https://github.com/stylbandeira/oiai-platform/commit/f2b5389bdbbfb5161099e7223d115df1ec2e4caf))
* correct web address ([99bb1f1](https://github.com/stylbandeira/oiai-platform/commit/99bb1f136d222d74b9c7da5c03833d33b7816e3a))
* correct web address ([99bb1f1](https://github.com/stylbandeira/oiai-platform/commit/99bb1f136d222d74b9c7da5c03833d33b7816e3a))

## [2.1.0](https://github.com/stylbandeira/oiai-platform/compare/api-v2.0.2...api-v2.1.0) (2026-10-13)


### Features

* create api health check ([4faae4b](https://github.com/stylbandeira/oiai-platform/commit/4faae4bbbe98c998603f5c44431feab54ddf1fcf))
* post deploy health check ([c90e715](https://github.com/stylbandeira/oiai-platform/commit/c90e715e860b0c539572043ec670d1b0ddf5eb50))
* post deploy health check ([c90e715](https://github.com/stylbandeira/oiai-platform/commit/c90e715e860b0c539572043ec670d1b0ddf5eb50))
* post deploy health check ([5ac8fda](https://github.com/stylbandeira/oiai-platform/commit/5ac8fdae011c72d8af9338a78223a49694f2a965))
* post deploy health check ([5ac8fda](https://github.com/stylbandeira/oiai-platform/commit/5ac8fdae011c72d8af9338a78223a49694f2a965))


### Bug Fixes

* adjust estimated price messages ([#32](https://github.com/stylbandeira/oiai-platform/issues/32)) ([8450e89](https://github.com/stylbandeira/oiai-platform/commit/8450e894c417a0484d984edf52989f2967c834c9))
* **api:** avoid duplicate company route names ([d70c3a3](https://github.com/stylbandeira/oiai-platform/commit/d70c3a363804f9cf200d386ced8ea5c6ecf1e6f9))
* category description ([2273ed1](https://github.com/stylbandeira/oiai-platform/commit/2273ed1396458392dd34b5606375ff1fc717565b))
* category description ([2273ed1](https://github.com/stylbandeira/oiai-platform/commit/2273ed1396458392dd34b5606375ff1fc717565b))
* category description ([30b5f41](https://github.com/stylbandeira/oiai-platform/commit/30b5f4187aa154ad17c36453965ec2b074ce5d75))
* category description ([30b5f41](https://github.com/stylbandeira/oiai-platform/commit/30b5f4187aa154ad17c36453965ec2b074ce5d75))
* category description ([0c8aa50](https://github.com/stylbandeira/oiai-platform/commit/0c8aa50863dbb19263e3a313a653a94f9451f0b0))
* companies explicit naming ([01a403e](https://github.com/stylbandeira/oiai-platform/commit/01a403e5c079c51bbc39fbc73416dc37898f8db2))
* companies explicit naming ([a9f8720](https://github.com/stylbandeira/oiai-platform/commit/a9f8720cc6f5d2a2e7fd3b0c4d0db043353f2d5b))
* companies explicit naming ([a9f8720](https://github.com/stylbandeira/oiai-platform/commit/a9f8720cc6f5d2a2e7fd3b0c4d0db043353f2d5b))
* companies explicit naming ([2715df6](https://github.com/stylbandeira/oiai-platform/commit/2715df6c8999ab1bc08561a8ab3edf9417d4d0d7))
* correct isLoaded ([f62bfc0](https://github.com/stylbandeira/oiai-platform/commit/f62bfc07c571404dfd63afc879c28f598a734ce0))
* correct isLoaded ([f62bfc0](https://github.com/stylbandeira/oiai-platform/commit/f62bfc07c571404dfd63afc879c28f598a734ce0))
* correct isLoaded ([63f8f2e](https://github.com/stylbandeira/oiai-platform/commit/63f8f2ed721c1cdc135f11ffcba2bf1e11f51b0c))
* correct isLoaded ([63f8f2e](https://github.com/stylbandeira/oiai-platform/commit/63f8f2ed721c1cdc135f11ffcba2bf1e11f51b0c))
* correct product relationships ([655f02f](https://github.com/stylbandeira/oiai-platform/commit/655f02f2ef285b0fe588368b62e6d68eeb89dfae))
* correct quantity ([99b62b8](https://github.com/stylbandeira/oiai-platform/commit/99b62b8287bf7031a5c8d22c2de0236e13eacb5b))
* correct testing error ([b11df15](https://github.com/stylbandeira/oiai-platform/commit/b11df15fcb3935647cd622704c86ac78013a8eab))
* correct unkown category problem, and duplicity on product valida… ([963635b](https://github.com/stylbandeira/oiai-platform/commit/963635be9f81f82166e199ca2371edd11f3a09ae))
* correct unkown category problem, and duplicity on product validation ([963635b](https://github.com/stylbandeira/oiai-platform/commit/963635be9f81f82166e199ca2371edd11f3a09ae))
* correct unkown category problem, and duplicity on product validation ([af7f570](https://github.com/stylbandeira/oiai-platform/commit/af7f570ff37cca114be1fc1436d412abaa726f9f))
* correct unused import ([283b20a](https://github.com/stylbandeira/oiai-platform/commit/283b20a7ddee653c887ce7bd7beba7fbd05be555))
* disable email verification and adjust production CI ([0bb09e2](https://github.com/stylbandeira/oiai-platform/commit/0bb09e244b115086e98fa5e4b86bb9ed010c5f1f))
* disable email verification and adjust production CI ([0bb09e2](https://github.com/stylbandeira/oiai-platform/commit/0bb09e244b115086e98fa5e4b86bb9ed010c5f1f))
* duplicated routes ([2566e6c](https://github.com/stylbandeira/oiai-platform/commit/2566e6c764938040e78c65d2e75f32e044f2758b))


### Tests

* remove email verification tests ([671e639](https://github.com/stylbandeira/oiai-platform/commit/671e639b5092410aee6b135420190ef14c141a57))


### Maintenance

* disable email verification ([dc72104](https://github.com/stylbandeira/oiai-platform/commit/dc72104575f0b69d0ddcd11fda6df19425729dda))
* disable email verification ([dc72104](https://github.com/stylbandeira/oiai-platform/commit/dc72104575f0b69d0ddcd11fda6df19425729dda))
* disable email verification ([19a710e](https://github.com/stylbandeira/oiai-platform/commit/19a710e4cd96a7a0a58fbb6f4f7f6e8586ff3b4a))
* prepare production deployment ([3185c4e](https://github.com/stylbandeira/oiai-platform/commit/3185c4e9a5b70f3da6c73431a9f64e55f71b11c4))
* prepare production deployment ([44ebf6a](https://github.com/stylbandeira/oiai-platform/commit/44ebf6a72cb95e62052857e9d8bc9af92b5a4bee))
* prepare production deployment ([#33](https://github.com/stylbandeira/oiai-platform/issues/33)) ([1b1450b](https://github.com/stylbandeira/oiai-platform/commit/1b1450b3da1b1cfd2389d0f36260d837ce3bc913))
* production adjusts ([7f58575](https://github.com/stylbandeira/oiai-platform/commit/7f58575051e48930f3cd6e06b104adf14d4025f1))
* production adjusts ([7f58575](https://github.com/stylbandeira/oiai-platform/commit/7f58575051e48930f3cd6e06b104adf14d4025f1))
* production adjusts ([99163f1](https://github.com/stylbandeira/oiai-platform/commit/99163f110bc1d3e4927223b4fa7c7218afaaf5f7))
* production adjusts ([99163f1](https://github.com/stylbandeira/oiai-platform/commit/99163f110bc1d3e4927223b4fa7c7218afaaf5f7))

## [2.0.2](https://github.com/stylbandeira/oiai-platform/compare/api-v2.0.1...api-v2.0.2) (2026-09-30)


### Bug Fixes

* allow different issue dates ([#27](https://github.com/stylbandeira/oiai-platform/issues/27)) ([faa03cb](https://github.com/stylbandeira/oiai-platform/commit/faa03cb041837bb793d582f4a4c1be7bb02c315c))

## [2.0.1](https://github.com/stylbandeira/oiai-platform/compare/api-v2.0.0...api-v2.0.1) (2026-09-30)


### Bug Fixes

* added unities counting ([#24](https://github.com/stylbandeira/oiai-platform/issues/24)) ([6540e2c](https://github.com/stylbandeira/oiai-platform/commit/6540e2ca82d907a4970d6f424194128f47e9f9de))

## [2.0.0](https://github.com/stylbandeira/oiai-platform/compare/api-v1.0.0...api-v2.0.0) (2026-09-29)


### ⚠ BREAKING CHANGES

* **api:** monitor jobs, reindexing searching logs. prevent repeated reindexations.
* **api:** create searching improvement measure
* **api:** create new product renormalization
* **api:** create shopping list requirements, convertion using base unity, product combination contract, system now compare prices by unity quantity
* **api:** create product normalized decisions
* **api:** update asyncronically product indexes after creation and updation

### Features

* add fuzzysearch to search ([2cc1b0d](https://github.com/stylbandeira/oiai-platform/commit/2cc1b0dd8eef56b27f1b7c016110d28930319bb6))
* adjust .env-testing ([4b90786](https://github.com/stylbandeira/oiai-platform/commit/4b9078604233bf7f53804f794f6d6a4af08531d1))
* alter allowed origins ([6d4363e](https://github.com/stylbandeira/oiai-platform/commit/6d4363ed390025bfc97ece1627a22c5ebbcbb1f8))
* **api,web:** restore changes from pull request 20 ([9da2f7e](https://github.com/stylbandeira/oiai-platform/commit/9da2f7e3be7b2cebdb0dd730c6f7c6077a80abd8))
* **api:** adjusts product normalization confidence ([4206b47](https://github.com/stylbandeira/oiai-platform/commit/4206b4764e34fb1a2b1dda5cd4ca0d21416b10d3))
* **api:** adjusts route and validate decision via name similarity ([40ea9b2](https://github.com/stylbandeira/oiai-platform/commit/40ea9b2cec100e2feca704c1cfa834949cb3b432))
* **api:** alter convertion factor to decimal ([24fc412](https://github.com/stylbandeira/oiai-platform/commit/24fc412b861539cabb0f0e34dc89e817f90ee91d))
* **api:** alter convertion factor type ([05d52bb](https://github.com/stylbandeira/oiai-platform/commit/05d52bb66f500c46803d6860dd5351a066fa64d4))
* **api:** alter unities and convertion factor type ([274b619](https://github.com/stylbandeira/oiai-platform/commit/274b619d4afc28e0bc960e9e6b6d3116f888444d))
* **api:** apply quantity and unity when validated on product normalization ([7b2a6ac](https://github.com/stylbandeira/oiai-platform/commit/7b2a6ac0ce3060a3b0f03b3e4ca2b4c2b5e972ab))
* **api:** create milograma unity ([85c4d66](https://github.com/stylbandeira/oiai-platform/commit/85c4d6661b94dde954e9e9dabe21bb2e4cfaa705))
* **api:** create new product renormalization ([694e9be](https://github.com/stylbandeira/oiai-platform/commit/694e9be31f1dfff1af017282cf530aed4b303aa3))
* **api:** create product normalized decisions ([dc0c18d](https://github.com/stylbandeira/oiai-platform/commit/dc0c18d62d92b972d6817bc6fe4f0ab1ceb08ae1))
* **api:** create product search service using Meilisearch with MySQL fallback ([73d7f30](https://github.com/stylbandeira/oiai-platform/commit/73d7f30134b5c4afffc7df3d3122853803a08cda))
* **api:** create product_types table, controller and models ([d508b70](https://github.com/stylbandeira/oiai-platform/commit/d508b70e9fad2ae353387decdda9711ab736661e))
* **api:** create searching improvement measure ([1744181](https://github.com/stylbandeira/oiai-platform/commit/1744181d2b703aaced4eb911e8006dd2afa8ea12))
* **api:** create shopping list requirements, convertion using base unity, product combination contract, system now compare prices by unity quantity ([c9f0247](https://github.com/stylbandeira/oiai-platform/commit/c9f0247f6102a5ffa06d17306572f17c187360ac))
* **api:** define product normalization decisions confidence ([512fe29](https://github.com/stylbandeira/oiai-platform/commit/512fe294a24826737bbf57f9c9d3355bd0bd12e8))
* **api:** monitor jobs, reindexing searching logs. prevent repeated reindexations. ([104ac59](https://github.com/stylbandeira/oiai-platform/commit/104ac590df105fbbd422460ff98eb57eff4aa134))
* **api:** name, unity and quantity validation can happen on a single product ([a49f4ab](https://github.com/stylbandeira/oiai-platform/commit/a49f4abec6a9d916ed6f298202ff8565d7e4eb96))
* **api:** return refreshed unity when store normalization decision ([4c682ea](https://github.com/stylbandeira/oiai-platform/commit/4c682eaad271af0670c783c75b4da3a2295dc9e3))
* **api:** store normalizated date on products ([6b5bc15](https://github.com/stylbandeira/oiai-platform/commit/6b5bc15720c02c3f5cc6481e3ac43db2ef847434))
* **api:** update asyncronically product indexes after creation and updation ([bfc4872](https://github.com/stylbandeira/oiai-platform/commit/bfc487228531314768e7f9ac6fd3a1def4709664))
* creates CI and add PHPStan ([ee594a7](https://github.com/stylbandeira/oiai-platform/commit/ee594a795ba353f8b8fa672ce5004ec3edf1f22e))
* creates CI and add PHPStan ([b01e9aa](https://github.com/stylbandeira/oiai-platform/commit/b01e9aa6eb63a0022d02dbf59c7ba8085faa926e))
* install Meilisearch, configure and create Product Reindex command ([937265a](https://github.com/stylbandeira/oiai-platform/commit/937265ab52d3510023ff578a9854915a6ccbbc55))


### Bug Fixes

* pint fixes ([fb27887](https://github.com/stylbandeira/oiai-platform/commit/fb2788703871380424e57e2465efabc80af46872))


### Refactoring

* ?? ([3475812](https://github.com/stylbandeira/oiai-platform/commit/3475812336305cc4967f172f475aaa25dd47dde9))
* adjusts CI ([89a71e3](https://github.com/stylbandeira/oiai-platform/commit/89a71e36ad49c661f4a04ffb1ff45b3757964833))
* Adjusts user resource ([10aa249](https://github.com/stylbandeira/oiai-platform/commit/10aa2490b3b246125f4517ae3218a032d9038f5c))
* adjusts userType and User type; and turns admin registration forbidden ([107d2e2](https://github.com/stylbandeira/oiai-platform/commit/107d2e26a268037ee195aea5767100ff676cabdc))
* adjusts with PHPStan ([2b1a63c](https://github.com/stylbandeira/oiai-platform/commit/2b1a63c6a3605756b7fa8adeffe4ba1a73033f52))
* pint corrections ([cf85923](https://github.com/stylbandeira/oiai-platform/commit/cf85923bd6420f3efaaca176d9ebe1886e2f9928))
* returns user with notifications ([518947b](https://github.com/stylbandeira/oiai-platform/commit/518947b6114357261b803fef91c5e0cae24acb17))


### Documentation

* versioning ([c9ea36f](https://github.com/stylbandeira/oiai-platform/commit/c9ea36f13800cbbcf6d89eb03ca60277905c282b))
* versioning ([e7ab782](https://github.com/stylbandeira/oiai-platform/commit/e7ab7826f3e20de7ae6233c7782ab91ae736e759))


### Tests

* **api:** test mySql product search, search logging, product name normalizer and product search ranker . ([d76b043](https://github.com/stylbandeira/oiai-platform/commit/d76b04352bc12885071fa67de677a331c137c7e9))
* **api:** test repeated correction reaches confidence and is reused ([a51a1dc](https://github.com/stylbandeira/oiai-platform/commit/a51a1dc57c574f06a7ebac4671f4e0259c6f4afc))
* **api:** test that when unity and quantity is setted, is removed from normalized_name ([e76030e](https://github.com/stylbandeira/oiai-platform/commit/e76030ef757ea3cc52644c1e265ce7e9e70091a6))
* **api:** update migration for testing ([2274d6b](https://github.com/stylbandeira/oiai-platform/commit/2274d6bd67b9247474b9dcdf18348c7918efc6cf))
* **api:** update product normalization decision tests ([dcae532](https://github.com/stylbandeira/oiai-platform/commit/dcae532a32f89df5dc538953dca975794afa4631))
* testing general CI ([5f3d8c2](https://github.com/stylbandeira/oiai-platform/commit/5f3d8c2e8b0ec7943e0c0e504e527c6cc37439ce))
* testing general CI ([1527da4](https://github.com/stylbandeira/oiai-platform/commit/1527da48804d7675197705753e7e084be6a9b026))


### Maintenance

* add larastan ([e73bb2c](https://github.com/stylbandeira/oiai-platform/commit/e73bb2c4b79810a90e12abf9b0e7299b7022885e))
* att dependencies ([8d01ed2](https://github.com/stylbandeira/oiai-platform/commit/8d01ed2853062055374e4de13b1932219181e822))
* connect monorepo migration to main history ([d1eb7af](https://github.com/stylbandeira/oiai-platform/commit/d1eb7af6204d972a2236acb6ae2eb6452cf7703a))
* correct with LaravelStan ([fc62d7e](https://github.com/stylbandeira/oiai-platform/commit/fc62d7e5964194d2adb62993345ffc6cd4bc7c0c))
* create changelog ([71e7966](https://github.com/stylbandeira/oiai-platform/commit/71e7966729eda9c8f3a7f80d798157d45aa85ac2))
* create changelog ([aed0ee9](https://github.com/stylbandeira/oiai-platform/commit/aed0ee9490837a8b43321973911fe01707f486e9))
* create frontend ci ([8a771f3](https://github.com/stylbandeira/oiai-platform/commit/8a771f31fa34092b29bdf461df0cac7edbb95467))
* final adjusts to migrate ([4099add](https://github.com/stylbandeira/oiai-platform/commit/4099add09349faddf857e14e8cd9a5232bd52df9))
* final adjusts to migrate ([68bb433](https://github.com/stylbandeira/oiai-platform/commit/68bb433d77215f476a1ae6b0f30a8d965d2a2bfc))
* migrate applications to monorepo ([5fda7c7](https://github.com/stylbandeira/oiai-platform/commit/5fda7c78bbf8bbb3a16b510b9b31eab9675611c6))
* pint corrections ([1a7b214](https://github.com/stylbandeira/oiai-platform/commit/1a7b2143a5ba554f442a5df77e972304656c123a))
* remove legacy frontend ([469936b](https://github.com/stylbandeira/oiai-platform/commit/469936b95b75304fd7dad8f753b4691e0d26d2d2))

## [Unreleased]

### Added

- Automação de CI, quality gate e releases independentes.
- Busca de produtos integrada ao Scout/Meilisearch.
- Documentação OpenAPI da API.

### Changed

- Respostas de autenticação padronizadas com `UserResource`.

### Fixed

- Registro público impedido de criar usuários administradores.

## [1.0.0] - 2026-09-23

### Added

- Primeira versão versionada da API Laravel.
- Autenticação, processamento de NFC-e, produtos, empresas e listas de compras.
- Integração com MySQL e Meilisearch.

### Security

- Autenticação baseada em Laravel Sanctum.
