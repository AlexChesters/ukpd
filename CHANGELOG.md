# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [8.1.2] - 2026-12-09
* Updates dependencies

## [8.1.1] - 2026-12-03
* Updates dependencies

## [8.1.0] - 2026-09-15
* Adds support for retrieving crimes within a street-level custom area
* Retries rate-limited API requests using the response's `retry_after` value

## [8.0.0] - 2026-09-15
* Removes support for Node.js 20.x
* Adds support for Node.js 24.x
* Updates dependencies
* Updates forces methods return type

## [7.0.1] - 2025-08-05
* Fix incorrect `main` and `types` field in `package.json`
* Adds typescript examples

## [7.0.0] - 2025-08-05
* Removes internal use of `isomorphic-fetch`
    * This means that this library must be run in an environment where `fetch` is available
* Updates internal linting settings
* Updates dependencies

## [6.0.0] - 2025-04-17
* Removes support for Node.js 16.x
* Removes support for Node.js 18.x
* Adds support for Node.js 22.x
* Updates dependencies

## [5.0.2] - 2024-10-10
* Updates dependencies

## [5.0.1] - 2023-10-03
* Updates dependencies

## [5.0.0] - 2023-06-21
* Removes support for Node.js 14.x
* Adds support for Node.js 20.x

## [4.1.1] - 2023-03-28
* Updates dependencies

## [4.1.0] - 2022-11-24
* Adds support for Node.js 18.x

## [4.0.0] - 2022-05-13
* Removes support for Node.js 12.x (EOL as of April 2022)

## [3.1.1] - 2022-05-13
* Updates dependencies

## [3.1.0] - 2022-01-13
* Add support for Node.js 16.x
* Update dependencies

## [3.0.4] - 2021-09-15
* Updated dependencies

## [3.0.3] - 2021-06-03
* Updated dependencies

## [3.0.2] - 2021-02-26
* Fixes two security vulnerabilities
    * [CVE-2020-15168](https://github.com/advisories/GHSA-w7rc-rwvf-8q5r)
    * [CVE-2020-7789](https://github.com/advisories/GHSA-5fw9-fq32-wv5p)

## [3.0.1] - 2020-07-22
* Fixes two security vulnerabilities
    * [lodash (#1523)](https://www.npmjs.com/advisories/1523)
    * [minimist (#1179)](https://www.npmjs.com/advisories/1179)

## [3.0.0] - 2020-07-02
* Updates `.stopAndSearch` function to take a police force identifier, rather than
latitude and longitude.

Before:
```javascript
await UKPD.stopAndSearch('52.629729', '-1.131592')
```

After:
```javascript
await UKPD.stopAndSearch('cheshire')
```

Police force identifiers can be retrieved by calling `UKPD.forces()`

## [2.0.1] - 2020-07-02
* Fixes a bug where test files were not compiled correctly

## [2.0.0] - 2020-07-02
* Drops support for browsers, focusing solely on Node.js
    * Browser support has been broken for a while and there is currently no
    plans to re-introduce it
* Adds complete type definitions for all methods return types
* Adds examples for all available methods

## [1.4.3] - 2020-07-02
* Adds CHANGELOG, changes are tracked here from now on

## [1.0.0] - 2017-12-06
* First release of the library
