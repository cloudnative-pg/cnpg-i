# Changelog

## [0.6.1](https://github.com/cloudnative-pg/cnpg-i/compare/v0.6.0...v0.6.1) (2026-12-11)


### Bug Fixes

* **ci:** drop stdout from check-uncommitted ([ab14bf5](https://github.com/cloudnative-pg/cnpg-i/commit/ab14bf5c4df7186f073498605160b83e6b8142d2))
* **deps:** update all non-major go dependencies ([#364](https://github.com/cloudnative-pg/cnpg-i/issues/364)) ([844533c](https://github.com/cloudnative-pg/cnpg-i/commit/844533cefd64337214e051d8b77e6301b351269f))
* **deps:** update module google.golang.org/grpc to v1.83.0 ([#358](https://github.com/cloudnative-pg/cnpg-i/issues/358)) ([fe95b9b](https://github.com/cloudnative-pg/cnpg-i/commit/fe95b9b1c6423ac98ef79d4f3c2e093df598351c))
* **deps:** update module google.golang.org/grpc to v1.84.0 ([#370](https://github.com/cloudnative-pg/cnpg-i/issues/370)) ([a5b438f](https://github.com/cloudnative-pg/cnpg-i/commit/a5b438fabda5f922740770d8c9e4c190a620c0ed))
* **deps:** update module google.golang.org/grpc to v1.85.0 ([b04b193](https://github.com/cloudnative-pg/cnpg-i/commit/b04b1932f46867c9a3334f7ee20d72073abbcd55))
* **deps:** update module google.golang.org/grpc to v1.85.1 ([b0d965f](https://github.com/cloudnative-pg/cnpg-i/commit/b0d965f589fdf696da2c1c41031c2e8a1f759148))
* **deps:** update module google.golang.org/grpc to v1.86.0 ([#394](https://github.com/cloudnative-pg/cnpg-i/issues/394)) ([f107927](https://github.com/cloudnative-pg/cnpg-i/commit/f10792756030f706973b9040ea15c728968f4d2f))

## [0.6.0](https://github.com/cloudnative-pg/cnpg-i/compare/v0.5.0...v0.6.0) (2026-07-20)


### Features

* add check_empty_wal_archive to WAL and RestoreJobHooks requests ([#353](https://github.com/cloudnative-pg/cnpg-i/issues/353)) ([b981bcc](https://github.com/cloudnative-pg/cnpg-i/commit/b981bcc6982eaf1b193e3f4e2885f30671335145))
* **ip:** assign copyright to the Linux Foundation ([#307](https://github.com/cloudnative-pg/cnpg-i/issues/307)) ([7c4dcdc](https://github.com/cloudnative-pg/cnpg-i/commit/7c4dcdc321fd4b0ffb89bf8224be1b3541338d81))
* **wal:** add restore mode to WALRestoreRequest ([#351](https://github.com/cloudnative-pg/cnpg-i/issues/351)) ([f1298e9](https://github.com/cloudnative-pg/cnpg-i/commit/f1298e9457b26b4e9173c50cbc2d7f4394e00fee))


### Bug Fixes

* **deps:** update module google.golang.org/grpc to v1.80.0 ([#299](https://github.com/cloudnative-pg/cnpg-i/issues/299)) ([ff6975c](https://github.com/cloudnative-pg/cnpg-i/commit/ff6975c23c3fbe48524030046dd810e9341d1a14))
* **deps:** update module google.golang.org/grpc to v1.81.0 ([#312](https://github.com/cloudnative-pg/cnpg-i/issues/312)) ([9219a73](https://github.com/cloudnative-pg/cnpg-i/commit/9219a73aef47b1a94f7e52754f05bdf1f63a9383))
* **deps:** update module google.golang.org/grpc to v1.81.1 ([#324](https://github.com/cloudnative-pg/cnpg-i/issues/324)) ([23ecd6e](https://github.com/cloudnative-pg/cnpg-i/commit/23ecd6e171169970d0323c5028c9467a85f37aea))
* **deps:** update module google.golang.org/grpc to v1.82.0 ([#347](https://github.com/cloudnative-pg/cnpg-i/issues/347)) ([062bd40](https://github.com/cloudnative-pg/cnpg-i/commit/062bd40d3788c0405b7c226c1c68cd7cecc110a1))
* **deps:** update module google.golang.org/grpc to v1.82.1 ([#352](https://github.com/cloudnative-pg/cnpg-i/issues/352)) ([f0c92a7](https://github.com/cloudnative-pg/cnpg-i/commit/f0c92a79eb15d188ee43dac50faa50e89f2012ba))

## [0.5.0](https://github.com/cloudnative-pg/cnpg-i/compare/v0.4.0...v0.5.0) (2026-03-30)


### Reverts

* remove requeue behavior from OperatorLifecycleResponse ([#297](https://github.com/cloudnative-pg/cnpg-i/issues/297)) ([01877c5](https://github.com/cloudnative-pg/cnpg-i/commit/01877c553d3a85242199577f1351c77837b8592c))

## [0.4.0](https://github.com/cloudnative-pg/cnpg-i/compare/v0.3.1...v0.4.0) (2026-03-30)


### Features

* **lifecycle:** add requeue behavior to OperatorLifecycleResponse ([#292](https://github.com/cloudnative-pg/cnpg-i/issues/292)) ([aecc974](https://github.com/cloudnative-pg/cnpg-i/commit/aecc97488805aad85f1dfda04569630e983ed224))


### Bug Fixes

* **deps:** update module google.golang.org/grpc to v1.79.0 ([#282](https://github.com/cloudnative-pg/cnpg-i/issues/282)) ([f1d8e89](https://github.com/cloudnative-pg/cnpg-i/commit/f1d8e8907d46a9294f7fc2441bd66a320e52cd37))
* **deps:** update module google.golang.org/grpc to v1.79.1 ([#284](https://github.com/cloudnative-pg/cnpg-i/issues/284)) ([53c8a6e](https://github.com/cloudnative-pg/cnpg-i/commit/53c8a6ea0dc508b240133d9029374f0bef75c239))
* **deps:** update module google.golang.org/grpc to v1.79.2 ([#289](https://github.com/cloudnative-pg/cnpg-i/issues/289)) ([2b5fc75](https://github.com/cloudnative-pg/cnpg-i/commit/2b5fc7597b03f5dc440cb2b9838f909d0416e7e8))
* **deps:** update module google.golang.org/grpc to v1.79.3 ([#294](https://github.com/cloudnative-pg/cnpg-i/issues/294)) ([47462b9](https://github.com/cloudnative-pg/cnpg-i/commit/47462b93e243e69858bd91bbdb2c54e24c60adfa))

## [0.3.1](https://github.com/cloudnative-pg/cnpg-i/compare/v0.3.0...v0.3.1) (2025-12-24)


### Bug Fixes

* **deps:** update module google.golang.org/grpc to v1.75.0 ([#233](https://github.com/cloudnative-pg/cnpg-i/issues/233)) ([26ceed1](https://github.com/cloudnative-pg/cnpg-i/commit/26ceed1c2dd59b98e38c1eaa3a0cacdee5630bbc))
* **deps:** update module google.golang.org/grpc to v1.75.1 ([#241](https://github.com/cloudnative-pg/cnpg-i/issues/241)) ([a8a88da](https://github.com/cloudnative-pg/cnpg-i/commit/a8a88dab58f18d71729e2a0f404a8f8b8309d81b))
* **deps:** update module google.golang.org/grpc to v1.76.0 ([#251](https://github.com/cloudnative-pg/cnpg-i/issues/251)) ([01df99b](https://github.com/cloudnative-pg/cnpg-i/commit/01df99bd9bd7160143661a863f8df2fe5f48b4b1))
* **deps:** update module google.golang.org/grpc to v1.77.0 ([#264](https://github.com/cloudnative-pg/cnpg-i/issues/264)) ([47d1153](https://github.com/cloudnative-pg/cnpg-i/commit/47d1153863e58e84a390b4cc4dd8b328f5191bb0))
* **deps:** update module google.golang.org/grpc to v1.78.0 ([#271](https://github.com/cloudnative-pg/cnpg-i/issues/271)) ([5454e23](https://github.com/cloudnative-pg/cnpg-i/commit/5454e2399cfd2105018e1ef311f8535d802bcbab))
* **deps:** update module google.golang.org/protobuf to v1.36.10 ([#249](https://github.com/cloudnative-pg/cnpg-i/issues/249)) ([4ca3111](https://github.com/cloudnative-pg/cnpg-i/commit/4ca3111c150e4b5ebbfaced5e3274426eb6674d3))
* **deps:** update module google.golang.org/protobuf to v1.36.11 ([#270](https://github.com/cloudnative-pg/cnpg-i/issues/270)) ([e1bfa46](https://github.com/cloudnative-pg/cnpg-i/commit/e1bfa4643744d0a8d6d0e95e4f8519bce6de99df))
* **deps:** update module google.golang.org/protobuf to v1.36.8 ([#235](https://github.com/cloudnative-pg/cnpg-i/issues/235)) ([1b62247](https://github.com/cloudnative-pg/cnpg-i/commit/1b62247a597aca0acad36814bde16c701f05c736))
* **deps:** update module google.golang.org/protobuf to v1.36.9 ([#240](https://github.com/cloudnative-pg/cnpg-i/issues/240)) ([86a67bf](https://github.com/cloudnative-pg/cnpg-i/commit/86a67bfe9b1d57e9af54a973d6899fe4544f74f1))

## [0.3.0](https://github.com/cloudnative-pg/cnpg-i/compare/v0.2.1...v0.3.0) (2025-08-11)


### Features

* add `cluster_definition` to `EnrichConfigurationRequest` ([#176](https://github.com/cloudnative-pg/cnpg-i/issues/176)) ([7cb5762](https://github.com/cloudnative-pg/cnpg-i/commit/7cb57628933b75045443de5850e7c470aef2a66c))
* add metrics support ([#219](https://github.com/cloudnative-pg/cnpg-i/issues/219)) ([963c368](https://github.com/cloudnative-pg/cnpg-i/commit/963c368523c25d2e4043609ecc2d9076a8d422c2))


### Bug Fixes

* **deps:** update module google.golang.org/grpc to v1.72.0 ([#202](https://github.com/cloudnative-pg/cnpg-i/issues/202)) ([fc84e0d](https://github.com/cloudnative-pg/cnpg-i/commit/fc84e0dee4f3459194f4f7bfd608364c5345ac89))
* **deps:** update module google.golang.org/grpc to v1.72.1 ([#211](https://github.com/cloudnative-pg/cnpg-i/issues/211)) ([d9bca68](https://github.com/cloudnative-pg/cnpg-i/commit/d9bca684bda3da86d4d82921f4fac45ffa5ba740))
* **deps:** update module google.golang.org/grpc to v1.72.2 ([#213](https://github.com/cloudnative-pg/cnpg-i/issues/213)) ([8147b47](https://github.com/cloudnative-pg/cnpg-i/commit/8147b4701a09ec3af04cfc397cd7d7d6142b17f5))
* **deps:** update module google.golang.org/grpc to v1.73.0 ([#216](https://github.com/cloudnative-pg/cnpg-i/issues/216)) ([d35c204](https://github.com/cloudnative-pg/cnpg-i/commit/d35c20496e1dd2948ba00fd49a6264b5934a36d9))
* **deps:** update module google.golang.org/grpc to v1.74.0 ([#221](https://github.com/cloudnative-pg/cnpg-i/issues/221)) ([7e18556](https://github.com/cloudnative-pg/cnpg-i/commit/7e1855607c8e8604cc34e538845d0cba75fdeff4))
* **deps:** update module google.golang.org/grpc to v1.74.1 ([#223](https://github.com/cloudnative-pg/cnpg-i/issues/223)) ([b582c8c](https://github.com/cloudnative-pg/cnpg-i/commit/b582c8c00fd867a4f022124503c36bf56fc3407b))
* **deps:** update module google.golang.org/grpc to v1.74.2 ([#224](https://github.com/cloudnative-pg/cnpg-i/issues/224)) ([91e0e1f](https://github.com/cloudnative-pg/cnpg-i/commit/91e0e1ff26be4bde2e7dc9d9e1cd0b7828c01e2c))
* **deps:** update module google.golang.org/protobuf to v1.36.7 ([#229](https://github.com/cloudnative-pg/cnpg-i/issues/229)) ([74c9971](https://github.com/cloudnative-pg/cnpg-i/commit/74c9971fdb0cfe77f78f3eb3d2254bc5139d4679))

## [0.2.1](https://github.com/cloudnative-pg/cnpg-i/compare/v0.2.0...v0.2.1) (2025-04-16)


### Bug Fixes

* **deps:** update module google.golang.org/grpc to v1.71.1 ([#188](https://github.com/cloudnative-pg/cnpg-i/issues/188)) ([6ab8365](https://github.com/cloudnative-pg/cnpg-i/commit/6ab8365bfe7d78acd8109870985e1c386b850492))
* **deps:** update pb files to protoc-gen-go 1.36.6 ([3b929a2](https://github.com/cloudnative-pg/cnpg-i/commit/3b929a277e8c924d0dd958b1d28bf96009d5c86d))

## [0.2.0](https://github.com/cloudnative-pg/cnpg-i/compare/v0.1.0...v0.2.0) (2025-03-27)


### Features

* **lifecycle:** add `evaluate` verb ([#169](https://github.com/cloudnative-pg/cnpg-i/issues/169)) ([de4ab51](https://github.com/cloudnative-pg/cnpg-i/commit/de4ab51537cbea0920aaf8b527a71bfba8ef12c0))


### Bug Fixes

* **deps:** update module google.golang.org/grpc to v1.71.0 ([#167](https://github.com/cloudnative-pg/cnpg-i/issues/167)) ([fd4ef16](https://github.com/cloudnative-pg/cnpg-i/commit/fd4ef16869dd864e8db48a7dbdde992fb05c8041))
* **deps:** update module google.golang.org/protobuf to v1.36.6 ([#177](https://github.com/cloudnative-pg/cnpg-i/issues/177)) ([2d2b274](https://github.com/cloudnative-pg/cnpg-i/commit/2d2b27435b6f26ece85f8ed6d2c7acba9c0f0fd9))

## 0.1.0 (2025-02-21)


### Features

* add `deregister` capabilities ([#75](https://github.com/cloudnative-pg/cnpg-i/issues/75)) ([9ea12e7](https://github.com/cloudnative-pg/cnpg-i/commit/9ea12e76a6ee41bc625cd81d9e66517b092299aa))
* add backup service ([#19](https://github.com/cloudnative-pg/cnpg-i/issues/19)) ([92ca0ea](https://github.com/cloudnative-pg/cnpg-i/commit/92ca0eaa10ad0dc88b7458b56331092453e9035f))
* add lifecycle hooks ([#20](https://github.com/cloudnative-pg/cnpg-i/issues/20)) ([5869c64](https://github.com/cloudnative-pg/cnpg-i/commit/5869c644788b8d4d3de0b5305bd0fc3c7f1be17b))
* add operator service type in the plugin metadata ([#6](https://github.com/cloudnative-pg/cnpg-i/issues/6)) ([7fcdddb](https://github.com/cloudnative-pg/cnpg-i/commit/7fcdddbaf7f46c89affcf3871ddd9fb51e691adc))
* add plugin metadata ([#7](https://github.com/cloudnative-pg/cnpg-i/issues/7)) ([e16cc54](https://github.com/cloudnative-pg/cnpg-i/commit/e16cc543b9bb875b02d10b4cfa015ebd3050ea22)), closes [#4](https://github.com/cloudnative-pg/cnpg-i/issues/4)
* add pre and post reconcile hooks ([#21](https://github.com/cloudnative-pg/cnpg-i/issues/21)) ([af27643](https://github.com/cloudnative-pg/cnpg-i/commit/af2764325710cd98881e211810d2a01f61b62d43))
* allow plugins to set the status ([#67](https://github.com/cloudnative-pg/cnpg-i/issues/67)) ([cf1ab8f](https://github.com/cloudnative-pg/cnpg-i/commit/cf1ab8fab2a05e7e28cb7ff1aa575a447d9e6634))
* operator reconciler specification ([#3](https://github.com/cloudnative-pg/cnpg-i/issues/3)) ([0b01870](https://github.com/cloudnative-pg/cnpg-i/commit/0b018708a768a8f4d59e99716a782e44cceb7ff2))
* pluggable dynamic controller ([#25](https://github.com/cloudnative-pg/cnpg-i/issues/25)) ([7d938f6](https://github.com/cloudnative-pg/cnpg-i/commit/7d938f60f998af1d336a669a2497d1cf68b9d582))
* postgres interface ([#42](https://github.com/cloudnative-pg/cnpg-i/issues/42)) ([b8e17e4](https://github.com/cloudnative-pg/cnpg-i/commit/b8e17e42e05c1dc5b640a1bbf2466b1fc193d267))
* remove MutatePod method ([#26](https://github.com/cloudnative-pg/cnpg-i/issues/26)) ([9afc581](https://github.com/cloudnative-pg/cnpg-i/commit/9afc58113460f207ca4fb83b6ba875caef1abb64))
* restore job entrypoint and capability ([#110](https://github.com/cloudnative-pg/cnpg-i/issues/110)) ([c704f46](https://github.com/cloudnative-pg/cnpg-i/commit/c704f46c20e0f2d2b4c1c1673ce55b25a7b972f9))
* service for management of WAL files ([#2](https://github.com/cloudnative-pg/cnpg-i/issues/2)) ([963073d](https://github.com/cloudnative-pg/cnpg-i/commit/963073d61df217fd6c2cd9f4ca77b4a57e623c04)), closes [#1](https://github.com/cloudnative-pg/cnpg-i/issues/1)


### Bug Fixes

* add cluster definition to MutatePod RPC call ([#10](https://github.com/cloudnative-pg/cnpg-i/issues/10)) ([2492dba](https://github.com/cloudnative-pg/cnpg-i/commit/2492dba8ebbd98f1da02a9e59d05e5a76beac8e6))
* **deps:** update all non-major go dependencies ([1ee4c59](https://github.com/cloudnative-pg/cnpg-i/commit/1ee4c59422aa56005b2c3f9394fc817c76275511))
* **deps:** update all non-major go dependencies ([caf6b1b](https://github.com/cloudnative-pg/cnpg-i/commit/caf6b1b23daa7a733ad2a6c321ab097660bbdd94))
* **deps:** update module google.golang.org/grpc to v1.65.0 ([94bb720](https://github.com/cloudnative-pg/cnpg-i/commit/94bb720bd7a555d5176f66f2793d1b562b550ca0))
* **deps:** update module google.golang.org/grpc to v1.66.0 ([f231bc4](https://github.com/cloudnative-pg/cnpg-i/commit/f231bc4189df9dcf604320b59cc34e9d553a7ec1))
* **deps:** update module google.golang.org/grpc to v1.66.1 ([956b196](https://github.com/cloudnative-pg/cnpg-i/commit/956b196c4d303a2a6ee13581de35c5617cd8ec92))
* **deps:** update module google.golang.org/grpc to v1.66.2 ([e35a41f](https://github.com/cloudnative-pg/cnpg-i/commit/e35a41f25a3cbf4e0d878fa14eb52015c3cd7915))
* **deps:** update module google.golang.org/grpc to v1.67.0 ([#98](https://github.com/cloudnative-pg/cnpg-i/issues/98)) ([6926a08](https://github.com/cloudnative-pg/cnpg-i/commit/6926a08b23857be1c9b6e125fb9d83758566472c))
* **deps:** update module google.golang.org/grpc to v1.67.1 ([7e24b2e](https://github.com/cloudnative-pg/cnpg-i/commit/7e24b2eccd507275f994b458189843d6d52a0f4c))
* **deps:** update module google.golang.org/grpc to v1.68.0 ([#121](https://github.com/cloudnative-pg/cnpg-i/issues/121)) ([d4d5b6a](https://github.com/cloudnative-pg/cnpg-i/commit/d4d5b6a7d6eda0028b087ade2cbd24c7c7c72adb))
* **deps:** update module google.golang.org/grpc to v1.68.1 ([#130](https://github.com/cloudnative-pg/cnpg-i/issues/130)) ([20a47b2](https://github.com/cloudnative-pg/cnpg-i/commit/20a47b2d919b1bfaf9f759a4d6d7e857fd6ab960))
* **deps:** update module google.golang.org/grpc to v1.69.0 ([#135](https://github.com/cloudnative-pg/cnpg-i/issues/135)) ([a34651f](https://github.com/cloudnative-pg/cnpg-i/commit/a34651fddaa6902c95f4cdc33841eae67cb9b55f))
* **deps:** update module google.golang.org/grpc to v1.69.2 ([#140](https://github.com/cloudnative-pg/cnpg-i/issues/140)) ([cbc4287](https://github.com/cloudnative-pg/cnpg-i/commit/cbc4287931eec44707a228028ead90ac53d9a989))
* **deps:** update module google.golang.org/grpc to v1.69.4 ([#147](https://github.com/cloudnative-pg/cnpg-i/issues/147)) ([d0f454f](https://github.com/cloudnative-pg/cnpg-i/commit/d0f454f240a215a7b4cc88476f1f3e664e827985))
* **deps:** update module google.golang.org/grpc to v1.70.0 ([#152](https://github.com/cloudnative-pg/cnpg-i/issues/152)) ([9aaf020](https://github.com/cloudnative-pg/cnpg-i/commit/9aaf020a9efe6b1d17325bbd5eabc735c85d553b))
* **deps:** update module google.golang.org/protobuf to v1.35.1 ([b209f8e](https://github.com/cloudnative-pg/cnpg-i/commit/b209f8e465716379308371ae5b48371159a50a97))
* **deps:** update module google.golang.org/protobuf to v1.35.2 ([#123](https://github.com/cloudnative-pg/cnpg-i/issues/123)) ([04f8945](https://github.com/cloudnative-pg/cnpg-i/commit/04f894529500f5721c10067a8e4459186a6a9110))
* **deps:** update module google.golang.org/protobuf to v1.36.0 ([#139](https://github.com/cloudnative-pg/cnpg-i/issues/139)) ([e526410](https://github.com/cloudnative-pg/cnpg-i/commit/e52641093a69541bafd197cc73f795c6308817c5))
* **deps:** update module google.golang.org/protobuf to v1.36.1 ([#141](https://github.com/cloudnative-pg/cnpg-i/issues/141)) ([bc221c3](https://github.com/cloudnative-pg/cnpg-i/commit/bc221c3954e3e4e7147a92c03809381364fc66ab))
* **deps:** update module google.golang.org/protobuf to v1.36.2 ([#144](https://github.com/cloudnative-pg/cnpg-i/issues/144)) ([04ac381](https://github.com/cloudnative-pg/cnpg-i/commit/04ac38195f85918a9d1ab38154e0ba5878249c4f))
* **deps:** update module google.golang.org/protobuf to v1.36.3 ([#149](https://github.com/cloudnative-pg/cnpg-i/issues/149)) ([aae311e](https://github.com/cloudnative-pg/cnpg-i/commit/aae311e780156d93553fcbaa66c59b50852abc4a))
* **deps:** update module google.golang.org/protobuf to v1.36.4 ([#153](https://github.com/cloudnative-pg/cnpg-i/issues/153)) ([3fc0e52](https://github.com/cloudnative-pg/cnpg-i/commit/3fc0e5299ed3f42acbf7ffb3c41c9f47b77064f5))
* **deps:** update module google.golang.org/protobuf to v1.36.5 ([#157](https://github.com/cloudnative-pg/cnpg-i/issues/157)) ([cd31008](https://github.com/cloudnative-pg/cnpg-i/commit/cd310088baa9401323d8af4dee9cf694eb4a8e8c))
* package names ([#30](https://github.com/cloudnative-pg/cnpg-i/issues/30)) ([b0b3107](https://github.com/cloudnative-pg/cnpg-i/commit/b0b310788fa1c097e139e31d661f124be91b94b7))
* reconciler package path ([#27](https://github.com/cloudnative-pg/cnpg-i/issues/27)) ([3624915](https://github.com/cloudnative-pg/cnpg-i/commit/362491594dde7a5360b24a0fd14c7e02715cab09))
* regenerate stub & skeleton ([#11](https://github.com/cloudnative-pg/cnpg-i/issues/11)) ([bc5f2ca](https://github.com/cloudnative-pg/cnpg-i/commit/bc5f2cab5e5949cc4e6dd0d2200613aea7330f20))
* remove maintainers from plugin metadata ([#12](https://github.com/cloudnative-pg/cnpg-i/issues/12)) ([a18f8f5](https://github.com/cloudnative-pg/cnpg-i/commit/a18f8f50cf36d1928a5d41ebeba192228cf6d2ea))
* remove stale constants ([#28](https://github.com/cloudnative-pg/cnpg-i/issues/28)) ([4adc035](https://github.com/cloudnative-pg/cnpg-i/commit/4adc03536d626577c919718d7d02bef89fbe366a))
* service capability order ([#14](https://github.com/cloudnative-pg/cnpg-i/issues/14)) ([bc73ed3](https://github.com/cloudnative-pg/cnpg-i/commit/bc73ed38c383c5e2b90c95ccb67a724e8354d5e7))
* use bytes for JSON serialization instead of strings ([#13](https://github.com/cloudnative-pg/cnpg-i/issues/13)) ([e99be6d](https://github.com/cloudnative-pg/cnpg-i/commit/e99be6d0cb8e89ded72d3ee80eacb5187b9996dd))
* use cluster definition in WAL service ([#17](https://github.com/cloudnative-pg/cnpg-i/issues/17)) ([4c0a1ac](https://github.com/cloudnative-pg/cnpg-i/commit/4c0a1ac46426d1c848d42f9f70b03cb1e07d5e22))
* use JSON patch instead of expecting the whole object ([#15](https://github.com/cloudnative-pg/cnpg-i/issues/15)) ([60e6b0f](https://github.com/cloudnative-pg/cnpg-i/commit/60e6b0f90cb4261817391d0c81e5f42685ff20da))
* workflow name ([#71](https://github.com/cloudnative-pg/cnpg-i/issues/71)) ([3b53627](https://github.com/cloudnative-pg/cnpg-i/commit/3b53627724590185381246c0e256ecf1de55c99d))
