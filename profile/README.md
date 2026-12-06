# moku

**A micro-kernel for TypeScript apps, and the frameworks built on it.**

The table is written by a workflow every 15 minutes, from `moku-release fleet` of [`@moku-labs/ci`](https://github.com/moku-labs/ci).

<!-- fleet:start -->
| Repo | CI | Release | Tag | npm | Not released | PRs | Old pins |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [ai](https://github.com/moku-labs/ai) | [🟢](https://github.com/moku-labs/ai/actions) | [🟢](https://github.com/moku-labs/ai/actions/workflows/publish.yml) | [v0.16.19](https://github.com/moku-labs/ai/releases/tag/v0.16.19) | 0.16.19 | 0 | [0](https://github.com/moku-labs/ai/pulls) | ci 1.5.10 |
| [ci](https://github.com/moku-labs/ci) | [🟢](https://github.com/moku-labs/ci/actions) | [🟢](https://github.com/moku-labs/ci/actions/workflows/publish.yml) | [v1.5.12](https://github.com/moku-labs/ci/releases/tag/v1.5.12) | 1.5.12 | 0 | [0](https://github.com/moku-labs/ci/pulls) | — |
| [claude](https://github.com/moku-labs/claude) | [🟢](https://github.com/moku-labs/claude/actions) | — | — | — | — | [0](https://github.com/moku-labs/claude/pulls) | — |
| [common](https://github.com/moku-labs/common) | [🟢](https://github.com/moku-labs/common/actions) | [🟢](https://github.com/moku-labs/common/actions/workflows/publish.yml) | [v0.3.12](https://github.com/moku-labs/common/releases/tag/v0.3.12) | 0.3.12 | 0 | [0](https://github.com/moku-labs/common/pulls) | ci 1.5.10 |
| [core](https://github.com/moku-labs/core) | [🟢](https://github.com/moku-labs/core/actions) | [🟢](https://github.com/moku-labs/core/actions/workflows/publish.yml) | [v1.7.6](https://github.com/moku-labs/core/releases/tag/v1.7.6) | 1.7.6 | 0 | [0](https://github.com/moku-labs/core/pulls) | ci 1.5.11 |
| [demos](https://github.com/moku-labs/demos) | [🟢](https://github.com/moku-labs/demos/actions) | — | — | — | — | [0](https://github.com/moku-labs/demos/pulls) | — |
| [editor](https://github.com/moku-labs/editor) | [🟢](https://github.com/moku-labs/editor/actions) | [🟢](https://github.com/moku-labs/editor/actions/workflows/publish.yml) | [v0.10.32](https://github.com/moku-labs/editor/releases/tag/v0.10.32) | 0.10.32 | 0 | [0](https://github.com/moku-labs/editor/pulls) | ci 1.5.11 |
| [game](https://github.com/moku-labs/game) | [🟢](https://github.com/moku-labs/game/actions) | [🟢](https://github.com/moku-labs/game/actions/workflows/publish.yml) | [v0.15.247](https://github.com/moku-labs/game/releases/tag/v0.15.247) | 0.15.247 | 0 | [1](https://github.com/moku-labs/game/pulls) | ci 1.5.10, native 0.3.23 |
| [native](https://github.com/moku-labs/native) | [🟢](https://github.com/moku-labs/native/actions) | [🟢](https://github.com/moku-labs/native/actions/workflows/publish.yml) | [v0.3.24](https://github.com/moku-labs/native/releases/tag/v0.3.24) | 0.3.24 | 0 | [1](https://github.com/moku-labs/native/pulls) | ci 1.5.10 |
| [room](https://github.com/moku-labs/room) | [🟢](https://github.com/moku-labs/room/actions) | [🟢](https://github.com/moku-labs/room/actions/workflows/publish.yml) | [v0.8.18](https://github.com/moku-labs/room/releases/tag/v0.8.18) | 0.8.18 | 0 | [0](https://github.com/moku-labs/room/pulls) | ci 1.5.10 |
| [site](https://github.com/moku-labs/site) | [🟢](https://github.com/moku-labs/site/actions) | — | — | — | — | [1 (1 bot)](https://github.com/moku-labs/site/pulls) | ci 1.5.10, editor 0.10.27, game 0.15.220, native 0.3.19, system 0.3.8 |
| [system](https://github.com/moku-labs/system) | [🟢](https://github.com/moku-labs/system/actions) | [🟢](https://github.com/moku-labs/system/actions/workflows/publish.yml) | [v0.3.9](https://github.com/moku-labs/system/releases/tag/v0.3.9) | 0.3.9 | 0 | [0](https://github.com/moku-labs/system/pulls) | ci 1.5.11 |
| [web](https://github.com/moku-labs/web) | [🟢](https://github.com/moku-labs/web/actions) | [🟢](https://github.com/moku-labs/web/actions/workflows/publish.yml) | [v2.4.29](https://github.com/moku-labs/web/releases/tag/v2.4.29) | 2.4.29 | 0 | [0](https://github.com/moku-labs/web/pulls) | ci 1.5.10 |
| [worker](https://github.com/moku-labs/worker) | [🟢](https://github.com/moku-labs/worker/actions) | [🟢](https://github.com/moku-labs/worker/actions/workflows/publish.yml) | [v0.20.11](https://github.com/moku-labs/worker/releases/tag/v0.20.11) | 0.20.11 | 0 | [0](https://github.com/moku-labs/worker/pulls) | ci 1.5.11 |

**Waits for a person**

- [game](https://github.com/moku-labs/game): PR #330 is green and not merged
- [native](https://github.com/moku-labs/native): PR #38 is green and not merged
- [site](https://github.com/moku-labs/site): PR #86 is green and not merged

<details>
<summary>Toolchain: 27 shared tools, 15 on more than one version, 26 behind npm</summary>

| Tool | Accepted | npm | Used by | Not on it |
| --- | --- | --- | --- | --- |
| @arethetypeswrong/cli | 0.18.3 | 0.18.5 | 9 | core 0.18.2 |
| @arethetypeswrong/core | 0.18.3 | 0.18.5 | 9 | core 0.18.2 |
| @axe-core/playwright | 4.14.0 | 4.14.1 | 2 | editor 4.13.0 |
| @biomejs/biome | 2.4.16 | 2.6.10 | 12 | core 2.4.2 |
| @cloudflare/workers-types | 4.20260621.1 | 5.20261203.1 | 2 | worker 4.20260617.1 |
| @playwright/test | 1.64.1 | 1.65.2 | 3 | editor 1.63.0, room 1.61.0 |
| @types/bun | 1.4.2 | 1.4.5 | 12 | ci 1.3.14 |
| eslint | 9.39.3 | 10.16.0 | 11 | core 9 |
| eslint-plugin-jsdoc | 62.6.0 | 65.7.2 | 12 | site 65.1.0 |
| globals | 17.4.0 | 17.15.0 | 11 | core 17.3.0 |
| happy-dom | 20.14.5 | 21.0.4 | 2 | web 20.9.0 |
| publint | 0.3.21 | 0.3.25 | 11 | core 0.3.17 |
| sharp | 0.35.5 | 0.35.6 | 2 | game 0.34.5 |
| typescript | 6.0.3 | 7.0.2 | 12 | site 7.0.2 |
| wrangler | 4.103.0 | 4.171.0 | 2 | site 4.95.0 |
| @vitest/coverage-istanbul | 4.0.18 | 5.1.2 | 12 | — |
| bun | 1.4.3 | 1.4.5 | 11 | — |
| eslint-config-biome | 2.1.3 | 2.1.3 | 11 | — |
| eslint-plugin-sonarjs | 4.0.0 | 4.2.3 | 11 | — |
| eslint-plugin-unicorn | 63.0.0 | 80.0.0 | 12 | — |
| jiti | 2.6.1 | 2.7.0 | 11 | — |
| lefthook | 2.1.1 | 2.3.1 | 11 | — |
| oxlint | 1.86.0 | 1.96.0 | 2 | — |
| pixi.js | 8.22.0 | 8.23.0 | 2 | — |
| tsdown | 0.22.1 | 0.23.8 | 11 | — |
| typescript-eslint | 8.58.0 | 8.74.0 | 11 | — |
| vitest | 4.0.18 | 5.1.2 | 12 | — |

</details>

<details>
<summary>Runtime dependencies: 15 behind npm</summary>

| Package | Repo | Version | npm |
| --- | --- | --- | --- |
| @shikijs/rehype | web | 3.22.0 | 4.6.0 |
| better-sqlite3 | ai | 12.11.1 | 13.2.0 |
| elkjs | editor | 0.12.0 | 0.12.2 |
| feed | web | 5.2.0 | 6.0.0 |
| immer | game | 11.1.18 | 11.2.14 |
| maxrects-packer | game | 2.7.3 | 3.0.0 |
| openai | ai | ^6.45.0 | 7.71.0 |
| p-limit | web | 6.2.0 | 7.3.3 |
| preact | editor | 10.29.8 | 11.3.0 |
| preact | site | 10.29.2 | 11.3.0 |
| preact-render-to-string | site | 6.6.0 | 6.8.3 |
| satori | web | 0.19.1 | 0.64.3 |
| sharp | ai | 0.35.5 | 0.35.6 |
| shiki | web | 3.22.0 | 4.6.0 |
| unist-util-visit | web | 5.1.0 | 5.2.0 |

</details>
<!-- fleet:end -->
