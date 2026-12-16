# Changelog

## [5.4.1](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v5.4.0...v5.4.1) (2026-12-16)


### Bug Fixes

* correct name of YAMLConfigDeprecationWarning ([b6334e0](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/b6334e0130f78db0d6b4ce4755a13a15e9392245))
* potential fix for errors during directory creation ([4f61cb8](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/4f61cb88c513923f50fae09e68e0aecb40f32ec5))

## [5.4.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v5.3.1...v5.4.0) (2026-11-19)


### Features

* add "coreactivityuitable" directory to default extraction whitelist ([708ddc0](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/708ddc07982ddb7623e07f971dd998dd53bd82f8))


### Bug Fixes

* correctly handle empty yaml config file ([1856b8d](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/1856b8dbce9ac55b0163570488350da8e0974cea))

## [5.3.1](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v5.3.0...v5.3.1) (2026-10-11)


### Bug Fixes

* upgrade config version ([a7d6d4e](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/a7d6d4e22e9b246f77bd650c26e5e214fd87ff5f))

## [5.3.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v5.2.1...v5.3.0) (2026-10-11)


### Features

* add pattern filter as extraction argument ([c53dadc](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/c53dadc31f76e2c99f62d3dca3f7cea9cbfa8d99))


### Bug Fixes

* update extract filter whitelist for latest game version ([caa88fa](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/caa88fa217b953337539407773e38e8ebf170388))

## [5.2.1](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v5.2.0...v5.2.1) (2026-09-05)


### Bug Fixes

* extract using download filter by default, ignoring config ([1468063](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/1468063bacfd80e53bf15d1feda4f06a9f4b7eae))

## [5.2.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v5.1.1...v5.2.0) (2026-09-03)


### Features

* add options for filtering import files to config ([5c2c278](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/5c2c278445b3dd39291e8d2993aff9b5db9205d3))
* add options to use download filter for import and extract to config ([5c2c278](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/5c2c278445b3dd39291e8d2993aff9b5db9205d3))
* filter files during import using download filter ([5c2c278](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/5c2c278445b3dd39291e8d2993aff9b5db9205d3))


### Bug Fixes

* add specific error message when download 404's ([dcf966d](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/dcf966d071afd35ea2fa0abdc0a894a5c90389cf))
* error when loading config and not all options of a group are present ([55f8f73](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/55f8f730aeb77b6344842806a772845ae901eb7b))

## [5.1.1](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v5.1.0...v5.1.1) (2026-08-29)


### Bug Fixes

* "islandachievement" in extract whitelist being matched like a directory ([beb6fff](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/beb6fff77d5623eac4c41477617e00d131e2e6ea))

## [5.1.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v5.0.0...v5.1.0) (2026-08-28)


### Features

* add progressbars to extraction routine ([f6628ba](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/f6628bab0a9bef93dad806e4f464293036749c0c))


### Bug Fixes

* immediately abort extraction when there is nothing to extract ([a6fa7f5](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/a6fa7f55cee7912c0154fd6bb1489128f4fad0c4))

## [5.0.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v4.7.1...v5.0.0) (2026-08-25)


### ⚠ BREAKING CHANGES

* add new TOML-based user configuration file, replacing YAML config

### Features

* add new TOML-based user configuration file, replacing YAML config ([669321f](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/669321f5b7634aaff08544ad0a7ede2f5826f0dd))
* add seperate settings for white- and blacklist, allowing simultaneous use of both ([669321f](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/669321f5b7634aaff08544ad0a7ede2f5826f0dd))
* add support for glob-style patterns in white- and blacklist ([669321f](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/669321f5b7634aaff08544ad0a7ede2f5826f0dd))
* add YAML to TOML config converter ([669321f](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/669321f5b7634aaff08544ad0a7ede2f5826f0dd))

## [4.7.1](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v4.7.0...v4.7.1) (2026-08-15)


### Bug Fixes

* when using auto-extract during update subroutine, only extract if any files were downloaded ([44da042](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/44da042d53633c584a7ad55527e535eac69e8ec1))

## [4.7.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v4.6.0...v4.7.0) (2026-07-26)


### Features

* additional command aliases "update", "u" and "e" ([cd32d0d](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/cd32d0da8645691770bcc2e6c6530fd75c3d973e))


### Bug Fixes

* supress UnityVersionFallbackWarning completely ([7f6e8a3](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/7f6e8a3b6359914bd9ef31d5a1156d87ddae336b))

## [4.6.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v4.5.0...v4.6.0) (2026-07-17)


### Features

* add "emoji" to default extraction list ([1142651](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/1142651da76510460bdff8656435290010e923fd))


### Bug Fixes

* add fallback unity version for files that have their version info stripped ([ebf5c58](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/ebf5c583412a6790877be1830db4106a8c16e79e))

## [4.5.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v4.4.0...v4.5.0) (2026-06-26)


### Features

* add argument to allow extraction of specific versions ([60d9534](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/60d9534e5c9b6300de2c96a584f9b82f94692e1e))
* add short-form CLI argument aliases ([a557a1a](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/a557a1afa656a9abbbda06e3fc983b585b0f529f))
* added argument to disable linked version extraction ([dc31c20](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/dc31c200295d320351f3ad0357cc8117a8287af9))


### Bug Fixes

* add missing extraction of linked versions after download ([c5d0381](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/c5d0381256e205695e10a3b99df0bd442927ffbd))

## [4.4.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v4.3.0...v4.4.0) (2026-05-26)


### Features

* update default extraction filter ([098c27d](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/098c27d88a7a6a9641dc487a049066832cbaa423))


### Bug Fixes

* correctly handle filepaths during directory extraction ([9348a89](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/9348a89bfceff1701cafcea96f680e1c5593af0b))


### Performance Improvements

* use multiprocessing for direct directory extraction ([0c5ef0e](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/0c5ef0edae6a671543b08d68995e55bfce48f08a))

## [4.3.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v4.2.0...v4.3.0) (2026-05-25)


### Features

* allow path based extraction using absolute filepaths ([77e53a2](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/77e53a2e38f8afe6cf74895ed003412786e840dd))
* automatically extract linked versions ([77e53a2](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/77e53a2e38f8afe6cf74895ed003412786e840dd))
* create new extraction subdirectory if one for the current version already exists ([256f558](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/256f558937ee23276edf0e36c427787004cc99db))
* extract files into seperate subfolder using version as name ([77e53a2](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/77e53a2e38f8afe6cf74895ed003412786e840dd))
* use new file naming scheme for duplicate file names on extract ([927e7d9](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/927e7d9dee0d299a8749e4c64127a8cbde702574))


### Bug Fixes

* add version type to extraction directory name ([9758beb](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/9758beba6e951987d2148fd17d762843bb560771))
* link with latest difflog version instead of latest server version ([526637f](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/526637f1ee6661c11f39a73a0fb18e2576f0fa7e))

## [4.2.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v4.1.0...v4.2.0) (2026-05-16)


### Features

* add extract argument to download subcommand ([db32ea9](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/db32ea9516e312d4af6890f201555f0ce1283934))

## [4.1.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v4.0.0...v4.1.0) (2026-05-12)


### Features

* add default useragent ([2bc24fe](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/2bc24fe5eb17b64d516f85b95565d469fa149375))
* support APKMirror .apkm files for import ([b761b38](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/b761b38b12021ab553a57230eb7f7efa8c61109e))


### Bug Fixes

* ensure AZL vtype is not None when linking ([b658033](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/b658033a1d1124776a0b7b085bbcefdf86251ebd))
* failing download with trailing space on version hash ([aeae21a](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/aeae21ad4c499acc11c82563cd4a5740ae77c2f1))
* handle asset download timeouts with 2 times retry ([c648bf5](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/c648bf50ca91fa5bd2d325b64480ec832b2e1ebf))
* potential issue during version linking if mainversion does not exist ([ef2b6de](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/ef2b6deff601d319112e97d9a9fcba10d8c828b9))


### Performance Improvements

* faster download with small files by allowing more files into connection pool ([952bc10](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/952bc103b6b3a86ff974c990ca5fbd3ac837379d))


### Documentation

* Update README ([af3aa48](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/af3aa48a4ee315227478a90ab26455f518044f57))

## [4.0.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v3.5.0...v4.0.0) (2026-05-02)


### ⚠ BREAKING CHANGES

* use unified script with subcommands for program startup

### Features

* add version linking between AZL and other version types for easier extraction ([#27](https://github.com/nobbyfix/AzurLane-AssetDownloader/issues/27)) ([45644b7](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/45644b77350fb412408b2f9de4dff36d85c77a1f))
* use unified script with subcommands for program startup ([a0efd8f](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/a0efd8f91422a60eb14e022d3c699582023e8cab))

## [3.5.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v3.4.4...v3.5.0) (2026-04-20)


### Features

* add console argument to skip error caused by unsupported version type ([fc4a17a](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/fc4a17a6f9360dbdbc48251343b818a6612072d7))
* add tqdm progress bars ([0a886f2](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/0a886f2b7db12e86c23cf27a5a5d29175aad2bfb))

## [3.4.4](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v3.4.3...v3.4.4) (2026-04-14)


### Bug Fixes

* remove deprecated (removed in 3.14) type arguments on BooleanOptionalAction ([2a2110f](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/2a2110f39562e8c56230f017a1b0bccf8e46981d))

## [3.4.3](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v3.4.2...v3.4.3) (2026-03-09)


### Bug Fixes

* caused during repair routine caused by missing None check ([c79af46](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/c79af463efc8cc35228e6125bf1a8cff824b5d08))
* crash at start of repair routine caused by wrong function arguments ([235a9b3](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/235a9b344fd5949614c5aa49fafbf5beb479a0a0))

## [3.4.2](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v3.4.1...v3.4.2) (2026-02-18)


### Bug Fixes

* dns error from aiodns caused by downstream dependency ([770de32](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/770de329becb92681bdfc6eceeb3f73b3b729272))

## [3.4.1](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v3.4.0...v3.4.1) (2025-08-16)


### Bug Fixes

* incorrect path construction leading to error ([06a127a](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/06a127ace3043751067291455280bf4eeccd4e54))

## [3.4.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v3.3.2...v3.4.0) (2025-08-08)


### Features

* allow extraction of entire directories ([24db4c3](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/24db4c35bd4834b42748ac03f52977d1ed761fa7))


### Bug Fixes

* crash when progressbar total is non-positive number ([5578cd1](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/5578cd132334a8dea4841c5350e6a36a9482a244))

## [3.3.2](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v3.3.1...v3.3.2) (2025-07-21)


### Bug Fixes

* downloads timing out too soon ([049d4f0](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/049d4f07b66c01c1836324b1a6c23c567401d11c))

## [3.3.1](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v3.3.0...v3.3.1) (2025-07-21)


### Bug Fixes

* add minimum aiohttp version to support new url syntax ([58e2df4](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/58e2df4a87e278f5af6269349d4fd2affdbbbcfd))

## [3.3.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v3.2.1...v3.3.0) (2025-07-19)


### Features

* add build and publishing to pypi ([824292a](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/824292a51740d76d73353fc9124450417ab41a13))

## [3.2.1](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v3.2.0...v3.2.1) (2025-07-19)


### Bug Fixes

* bump version number ([70888c3](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/70888c3c24074e45b59511227a44e34d1e42670b))

## [3.2.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v3.1.0...v3.2.0) (2025-07-09)


### Features

* progress bars when using repair ([bbdcf9d](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/bbdcf9d07ac2bcd074b5070b2b466d5ed04f367f))
* re-enable repair functionality with asyncio support ([d4006cd](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/d4006cd9b809bd276114d959d67a0afcefd3fccb))


### Bug Fixes

* add missing hash function on BundlePath class ([91cb722](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/91cb7228567f51e34c68631074cff4a6712c82dc))
* deletion skipped files not being added to hashfile ([39707f9](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/39707f90b488f25262571bb5eab49840ad0e5fee))
* inaccurate difflog when using repair after partial download ([0c9ad29](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/0c9ad2985dd804f3831c810be0278cb3df1f075f))

## [3.1.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v3.0.0...v3.1.0) (2025-07-06)


### Features

* disable check integrity functionality ([7ea2fa5](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/7ea2fa5874891d535751c0bb9e03d6ece8c06a33))


### Bug Fixes

* correctly parse comparison results used for import processing ([5b97ba9](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/5b97ba99ad4314d314d58795380ce3f4ad351e08))

## [3.0.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v2.2.0...v3.0.0) (2025-07-06)


### ⚠ BREAKING CHANGES

* The installation and usage has changed and are not compatible with previous versions. Please refer to the README for updated installation and usage instructions.

### Features

* restructure project to allow installation through pip ([db4cd3b](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/db4cd3bf85ab7f5b961c4b6919e2f8ec294212f7))


### Bug Fixes

* correctly handle config filepaths ([241cf96](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/241cf965c6c35f3b93082de21563ba4cb9a4475e))
* correctly import protobuf modules ([0b704ce](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/0b704cec26ccf068a9dab56ca1e51c6319f7e96e))

## [2.2.0](https://github.com/nobbyfix/AzurLane-AssetDownloader/compare/v2.1.0...v2.2.0) (2025-07-05)


### Features

* add license ([efa1929](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/efa1929c82350630841ad78096683a31032acaf5))
* add version ([752a46a](https://github.com/nobbyfix/AzurLane-AssetDownloader/commit/752a46aac5f1e8c87be70c9e50ef9ef595f3c895))
