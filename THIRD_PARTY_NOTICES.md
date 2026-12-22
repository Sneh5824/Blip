# Third-party notices

This file records third-party packages resolved by the committed npm lockfiles for Blip. It supplements (and does not replace) the upstream license files and notices shipped with those packages.

Blip's own source code remains licensed under the MIT License in [`LICENSE`](./LICENSE). These notices apply to third-party dependencies only; they do not change Blip's project license.

## Scope and method

- `package-lock.json` — workspace tooling.
- `backend/package-lock.json` — backend runtime and development dependencies.
- `frontend/package-lock.json` — frontend runtime and development dependencies.
- The inventory below is generated from the package versions and license declarations in those lockfiles. Rebuild it when lockfiles change.
- Package names are shown as `name@version`. A package may appear in more than one lockfile; scope labels identify where it is resolved.
- License identifiers are SPDX identifiers or SPDX license expressions as reported by package metadata, except where the note below explains an upstream metadata omission.

## Required attribution

### `caniuse-lite@1.0.30001819` — CC BY 4.0

Blip's frontend dependency tree includes `caniuse-lite`, which distributes browser-compatibility data from the Can I Use project.

> Browser compatibility data from Can I Use (`https://caniuse.com/`), by the Can I Use contributors; distributed in the `caniuse-lite` package maintained by Ben Briggs. Licensed under Creative Commons Attribution 4.0 International (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/ .

Source: https://github.com/browserslist/caniuse-lite

CC BY 4.0 requires appropriate credit, a link to the license, and an indication of changes if the material is modified. Preserve this attribution when redistributing the covered data. See the [CC BY 4.0 deed](https://creativecommons.org/licenses/by/4.0/) and [legal code](https://creativecommons.org/licenses/by/4.0/legalcode).

## License inventory

### MIT
- @alloc/quick-lru@5.2.0 (frontend)
- @jridgewell/gen-mapping@0.3.13 (frontend)
- @jridgewell/resolve-uri@3.1.2 (frontend)
- @jridgewell/sourcemap-codec@1.5.5 (frontend)
- @jridgewell/trace-mapping@0.3.31 (frontend)
- @monaco-editor/loader@1.7.0 (frontend)
- @monaco-editor/react@4.7.0 (frontend)
- @next/env@14.2.35 (frontend)
- @next/swc-darwin-arm64@14.2.33 (frontend)
- @next/swc-darwin-x64@14.2.33 (frontend)
- @next/swc-linux-arm64-gnu@14.2.33 (frontend)
- @next/swc-linux-arm64-musl@14.2.33 (frontend)
- @next/swc-linux-x64-gnu@14.2.33 (frontend)
- @next/swc-linux-x64-musl@14.2.33 (frontend)
- @next/swc-win32-arm64-msvc@14.2.33 (frontend)
- @next/swc-win32-ia32-msvc@14.2.33 (frontend)
- @next/swc-win32-x64-msvc@14.2.33 (frontend)
- @nodelib/fs.scandir@2.1.5 (frontend)
- @nodelib/fs.stat@2.0.5 (frontend)
- @nodelib/fs.walk@1.2.8 (frontend)
- @redis/bloom@5.12.1 (backend)
- @redis/client@5.12.1 (backend)
- @redis/json@5.12.1 (backend)
- @redis/search@5.12.1 (backend)
- @redis/time-series@5.12.1 (backend)
- @socket.io/component-emitter@3.1.2 (backend, frontend)
- @types/cors@2.8.19 (backend)
- @types/node@25.1.0 (backend)
- @types/trusted-types@2.0.7 (frontend)
- @types/ws@8.18.2 (backend)
- accepts@1.3.8 (backend)
- ansi-regex@5.0.1 (workspace)
- ansi-styles@4.3.0 (workspace)
- any-promise@1.3.0 (frontend)
- arg@5.0.2 (frontend)
- array-flatten@1.1.1 (backend)
- autoprefixer@10.4.27 (frontend)
- balanced-match@4.0.4 (backend)
- binary-extensions@2.3.0 (backend, frontend)
- body-parser@1.20.8 (backend)
- brace-expansion@5.0.12 (backend)
- braces@3.0.3 (backend, frontend)
- browserslist@4.29.4 (frontend)
- busboy@1.6.0 (frontend)
- bytes@3.1.2 (backend)
- call-bind-apply-helpers@1.0.2 (backend)
- call-bound@1.0.4 (backend)
- camelcase-css@2.0.1 (frontend)
- chalk@4.1.2 (workspace)
- chokidar@3.6.0 (backend, frontend)
- client-only@0.0.1 (frontend)
- color-convert@2.0.1 (workspace)
- color-name@1.1.4 (workspace)
- commander@4.1.1 (frontend)
- concurrently@9.2.1 (workspace)
- content-disposition@0.5.4 (backend)
- content-type@1.0.5 (backend)
- cookie-signature@1.0.7 (backend)
- cookie@0.7.2 (backend)
- cors@2.8.6 (backend)
- cssesc@3.0.0 (frontend)
- debug@2.6.9 (backend)
- debug@4.4.3 (backend, frontend)
- depd@2.0.0 (backend)
- destroy@1.2.0 (backend)
- dlv@1.1.3 (frontend)
- dunder-proto@1.0.1 (backend)
- ee-first@1.1.1 (backend)
- emoji-regex@8.0.0 (workspace)
- encodeurl@2.0.0 (backend)
- engine.io-client@6.6.7 (backend, frontend)
- engine.io-parser@5.2.3 (backend, frontend)
- engine.io@6.6.11 (backend)
- es-define-property@1.0.1 (backend)
- es-errors@1.3.0 (backend)
- es-object-atoms@1.1.2 (backend)
- escalade@3.2.0 (frontend, workspace)
- escape-html@1.0.3 (backend)
- etag@1.8.1 (backend)
- express@4.22.3 (backend)
- fast-glob@3.3.3 (frontend)
- fdir@6.5.0 (frontend)
- fill-range@7.1.1 (backend, frontend)
- finalhandler@1.3.2 (backend)
- forwarded@0.2.0 (backend)
- fraction.js@5.3.4 (frontend)
- fresh@0.5.2 (backend)
- fsevents@2.3.3 (backend, frontend)
- function-bind@1.1.2 (backend, frontend)
- get-intrinsic@1.3.0 (backend)
- get-proto@1.0.1 (backend)
- gopd@1.2.0 (backend)
- has-flag@3.0.0 (backend)
- has-flag@4.0.0 (workspace)
- has-symbols@1.1.0 (backend)
- hasown@2.0.2 (frontend)
- hasown@2.0.4 (backend)
- http-errors@2.0.1 (backend)
- iconv-lite@0.4.24 (backend)
- ipaddr.js@1.9.1 (backend)
- is-binary-path@2.1.0 (backend, frontend)
- is-core-module@2.16.1 (frontend)
- is-extglob@2.1.1 (backend, frontend)
- is-fullwidth-code-point@3.0.0 (workspace)
- is-glob@4.0.3 (backend, frontend)
- is-number@7.0.0 (backend, frontend)
- jiti@1.21.7 (frontend)
- js-tokens@4.0.0 (frontend)
- lilconfig@3.1.3 (frontend)
- lines-and-columns@1.2.4 (frontend)
- loose-envify@1.4.0 (frontend)
- marked@14.0.0 (frontend)
- math-intrinsics@1.1.0 (backend)
- media-typer@0.3.0 (backend)
- merge-descriptors@1.0.3 (backend)
- merge2@1.4.1 (frontend)
- methods@1.1.2 (backend)
- micromatch@4.0.8 (frontend)
- mime-db@1.52.0 (backend)
- mime-types@2.1.35 (backend)
- mime@1.6.0 (backend)
- monaco-editor@0.57.0 (frontend)
- ms@2.0.0 (backend)
- ms@2.1.3 (backend, frontend)
- mz@2.7.0 (frontend)
- nanoid@3.3.20 (frontend)
- negotiator@0.6.3 (backend)
- next@14.2.35 (frontend)
- node-releases@2.0.60 (frontend)
- nodemon@3.1.14 (backend)
- normalize-path@3.0.0 (backend, frontend)
- object-assign@4.1.1 (backend, frontend)
- object-hash@3.0.0 (frontend)
- object-inspect@1.13.4 (backend)
- on-finished@2.4.1 (backend)
- parseurl@1.3.3 (backend)
- path-parse@1.0.7 (frontend)
- path-to-regexp@0.1.13 (backend)
- picomatch@2.3.2 (backend, frontend)
- picomatch@4.0.7 (frontend)
- pify@2.3.0 (frontend)
- pirates@4.0.7 (frontend)
- postcss-import@15.1.0 (frontend)
- postcss-js@4.1.0 (frontend)
- postcss-load-config@6.0.1 (frontend)
- postcss-nested@6.2.0 (frontend)
- postcss-selector-parser@6.1.5 (frontend)
- postcss-value-parser@4.2.0 (frontend)
- postcss@8.4.31 (frontend)
- postcss@8.5.31 (frontend)
- proxy-addr@2.0.8 (backend)
- pstree.remy@1.1.8 (backend)
- queue-microtask@1.2.3 (frontend)
- range-parser@1.2.1 (backend)
- raw-body@2.5.3 (backend)
- react-dom@18.3.1 (frontend)
- react@18.3.1 (frontend)
- read-cache@1.0.0 (frontend)
- readdirp@3.6.0 (backend, frontend)
- redis@5.12.1 (backend)
- require-directory@2.1.1 (workspace)
- resolve@1.22.11 (frontend)
- reusify@1.1.0 (frontend)
- run-parallel@1.2.0 (frontend)
- safe-buffer@5.2.1 (backend)
- safer-buffer@2.1.2 (backend)
- scheduler@0.23.2 (frontend)
- send@0.19.2 (backend)
- serve-static@1.16.3 (backend)
- shell-quote@1.8.3 (workspace)
- side-channel-list@1.0.1 (backend)
- side-channel-map@1.0.1 (backend)
- side-channel-weakmap@1.0.2 (backend)
- side-channel@1.1.1 (backend)
- simple-update-notifier@2.0.0 (backend)
- socket.io-adapter@2.5.8 (backend)
- socket.io-client@4.8.4 (backend, frontend)
- socket.io-parser@4.2.7 (backend, frontend)
- socket.io@4.8.4 (backend)
- state-local@1.0.7 (frontend)
- statuses@2.0.2 (backend)
- streamsearch@1.1.0 (frontend)
- string-width@4.2.3 (workspace)
- strip-ansi@6.0.1 (workspace)
- styled-jsx@5.1.1 (frontend)
- sucrase@3.35.1 (frontend)
- supports-color@5.5.0 (backend)
- supports-color@7.2.0 (workspace)
- supports-color@8.1.1 (workspace)
- supports-preserve-symlinks-flag@1.0.0 (frontend)
- tailwindcss@3.4.19 (frontend)
- thenify-all@1.6.0 (frontend)
- thenify@3.3.1 (frontend)
- tinyglobby@0.2.15 (frontend)
- to-regex-range@5.0.1 (backend, frontend)
- toidentifier@1.0.1 (backend)
- tree-kill@1.2.2 (workspace)
- type-is@1.6.18 (backend)
- undefsafe@2.0.5 (backend)
- undici-types@7.16.0 (backend)
- unpipe@1.0.0 (backend)
- update-browserslist-db@1.3.4 (frontend)
- util-deprecate@1.0.2 (frontend)
- utils-merge@1.0.1 (backend)
- vary@1.1.2 (backend)
- wrap-ansi@7.0.0 (workspace)
- ws@8.21.3 (backend, frontend)
- xmlhttprequest-ssl@2.1.2 (backend, frontend)
- yargs@17.7.2 (workspace)


MIT-licensed packages are listed below. Preserve each package's upstream copyright and license notice when redistributing copies or substantial portions.

### ISC

License text: https://spdx.org/licenses/ISC.html

- anymatch@3.1.3 (backend, frontend)
- cliui@8.0.1 (workspace)
- electron-to-chromium@1.5.463 (frontend)
- fastq@1.20.1 (frontend)
- get-caller-file@2.0.5 (workspace)
- glob-parent@5.1.2 (backend, frontend)
- glob-parent@6.0.2 (frontend)
- graceful-fs@4.2.11 (frontend)
- ignore-by-default@1.0.1 (backend)
- inherits@2.0.4 (backend)
- picocolors@1.1.1 (frontend)
- semver@7.7.3 (backend)
- setprototypeof@1.2.0 (backend)
- touch@3.1.1 (backend)
- y18n@5.0.8 (workspace)
- yargs-parser@21.1.1 (workspace)

### Apache-2.0

License text: https://www.apache.org/licenses/LICENSE-2.0

- @swc/counter@0.1.3 (frontend)
- @swc/helpers@0.5.5 (frontend)
- baseline-browser-mapping@2.11.30 (frontend)
- cluster-key-slot@1.1.2 (backend)
- didyoumean@1.2.2 (frontend)
- rxjs@7.8.2 (workspace)
- ts-interface-checker@0.1.13 (frontend)

### BSD-2-Clause

License text: https://spdx.org/licenses/BSD-2-Clause.html

- dotenv@16.6.1 (backend)

### BSD-3-Clause

License text: https://spdx.org/licenses/BSD-3-Clause.html

- qs@6.16.1 (backend)
- source-map-js@1.2.2 (frontend)

### BlueOak-1.0.0

License text: https://blueoakcouncil.org/license/1.0.0

- minimatch@10.2.6 (backend)

### 0BSD

License text: https://spdx.org/licenses/0BSD.html

- tslib@2.8.1 (frontend, workspace)

### CC-BY-4.0

License text and attribution requirements: https://creativecommons.org/licenses/by/4.0/

- caniuse-lite@1.0.30001819 (frontend)

### (MPL-2.0 OR Apache-2.0)

This package offers either MPL-2.0 or Apache-2.0. License texts: https://spdx.org/licenses/MPL-2.0.html and https://www.apache.org/licenses/LICENSE-2.0 .

- dompurify@3.4.15 (frontend)

## Lockfile metadata omissions

The current lockfiles omit an SPDX `license` field for the following package records. The package's upstream distribution/repository identifies MIT licensing, but this was not declared in the lockfile metadata; verify the license file for the exact installed release when producing a redistributed bundle:

- `busboy@1.6.0` — upstream project: https://github.com/mscdex/busboy (MIT; package metadata uses a legacy license declaration).
- `streamsearch@1.1.0` — upstream project: https://github.com/mscdex/streamsearch (MIT; package metadata uses a legacy license declaration).
- `xmlhttprequest-ssl@2.1.2` — upstream project: https://github.com/mjwwit/node-XMLHttpRequest (MIT; package metadata uses a legacy license declaration).

## General redistribution guidance

- Keep this file and the upstream license/notice files when redistributing dependency code.
- For Apache-2.0 packages, include the Apache license text and preserve any upstream `NOTICE` file if one is supplied.
- For BSD and ISC packages, preserve their copyright and license notices.
- For MIT packages, preserve the copyright and permission notice.
- This inventory is a snapshot of the committed lockfiles, not a legal opinion or a substitute for checking the exact contents of a release artifact.

## License references

- MIT: https://spdx.org/licenses/MIT.html
- ISC: https://spdx.org/licenses/ISC.html
- Apache-2.0: https://www.apache.org/licenses/LICENSE-2.0
- BSD-2-Clause: https://spdx.org/licenses/BSD-2-Clause.html
- BSD-3-Clause: https://spdx.org/licenses/BSD-3-Clause.html
- Blue Oak Model License 1.0.0: https://blueoakcouncil.org/license/1.0.0
- 0BSD: https://spdx.org/licenses/0BSD.html
- CC BY 4.0: https://creativecommons.org/licenses/by/4.0/
- MPL-2.0: https://spdx.org/licenses/MPL-2.0.html
