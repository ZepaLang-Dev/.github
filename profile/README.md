# ZepaLang ⚡

**Build boldly. Learn clearly.**

Zepa is a simple AI-native programming language for writing, checking, and safely running AI-agent and backend applications — and building them as native binaries.

> မြန်မာလို: Zepa သည် AI agent နှင့် backend application များကို ရိုးရိုးရှင်းရှင်း ရေးသား၊ စစ်ဆေး၊ လုံခြုံစွာ run ပြီး native binary အဖြစ် ထုတ်နိုင်ရန် ဖန်တီးထားသော language ဖြစ်သည်။
>
> အခြေအနေ (2026-12-31): v2.14.0 Latest (Linux + Windows, macOS ကျန်), registry package 79 ခု live (`web` 0.3.0, `auth` 0.2.0), `http_serve` က master တွင် v2.15 အတွက် (v2.14 တွင်မပါ), Studio 88 registry entries (79 packages, `web` 0.3.0, `auth` 0.2.0), 18 examples / WASM v2.14.0, zepa-skills v0.2.0 (Agent Skills + MCP 9 tools).

## Start here

| I want to… | Go to |
|---|---|
| Learn Zepa step by step (EN/MM lessons) | [Zepa-Docs live](https://zepalang-dev.github.io/Zepa-Docs/) ([repo](https://github.com/ZepaLang-Dev/Zepa-Docs)) |
| Try Zepa in browser (playground/templates/registry — 88 registry entries (79 packages, `web` 0.3.0, `auth` 0.2.0), 18 examples, install with `zepa add`; browser Playground runs the real Zepa evaluator compiled to WebAssembly, WASM pinned to v2.14.0, subset fallback if WASM fails to load) | [Zepa Studio](https://zepalang-dev.github.io/zepa-studio/) ([repo](https://github.com/ZepaLang-Dev/zepa-studio)) |
| See real sample programs | [zepa-samples](https://github.com/ZepaLang-Dev/zepa-samples) |
| Start an API project | [zepa-starter](https://github.com/ZepaLang-Dev/zepa-starter) |
| Find packages | [zepa-packages](https://github.com/ZepaLang-Dev/zepa-packages) — registry live: `test`/`json`/`log`/`sqlite`/`jwt`/`csv`/`http`/`math`/`datetime`/`validate` 0.1.0, `web` 0.3.0, `auth` 0.2.0 (79 live packages) ([index](https://zepalang-dev.github.io/zepa-packages/index.json)) |
| Editor highlighting / grammar | [zepa-grammar](https://github.com/ZepaLang-Dev/zepa-grammar) |
| Build a web app with Zepa Web (Shape/Action/Screen, web 0.3.0 live; http_serve on master for v2.15) | [zepa-web](https://github.com/ZepaLang-Dev/zepa-web) · [web docs EN/MM](https://zepalang-dev.github.io/zepa-web-docs/site/) ([repo](https://github.com/ZepaLang-Dev/zepa-web-docs)) |
| Use Zepa from Rust / Go / Python / JavaScript (SDKs v0.3.0 published) | [Rust](https://github.com/ZepaLang-Dev/zepa-sdk-rust) · [Go](https://github.com/ZepaLang-Dev/zepa-sdk-go) · [Python](https://github.com/ZepaLang-Dev/zepa-sdk-python) · [JavaScript](https://github.com/ZepaLang-Dev/zepa-sdk-js) |
| Get Zepa support in VS Code (Marketplace v0.3.1) | [ZepaLang for VS Code (Marketplace)](https://marketplace.visualstudio.com/items?itemName=ArkarYan.zaplang-support) ([repo](https://github.com/ZepaLang-Dev/zepa-vscode-extension)) |
| Language source + releases | [hidecard/zepa](https://github.com/hidecard/zepa) |
| Teach your AI agent real Zepa — Agent Skills + MCP server for Claude Code, Codex and Cursor | [zepa-skills](https://github.com/ZepaLang-Dev/zepa-skills) |

## Hello, Zepa

```zepa
fn main():
    say "Hello, Zepa!"
```


     
     
## Status (honest)

- **v2.14.0 — Latest release: Typed Host Runtime, LSP, and Package Manager (tag on `d06d705`) — Linux + Windows**
  Linux x86_64 (`zepa-2.14.0-linux-x86_64.tar.gz`, 4.43 MB) and Windows x86_64 (`zepa-2.14.0-windows-x86_64.zip`, 3.95 MB) archives with per-archive `.sha256` files are attached.
  **macOS pending:** no macOS archive, code signature, or release manifest in v2.14.0 yet; B4 platform evidence is partial (Linux/Windows required, Darwin optional/pending).
  `http_serve` is on `master` for v2.15 and is not in v2.14.0.
  Release: https://github.com/hidecard/zepa/releases/tag/v2.14.0
  Roadmap: https://github.com/hidecard/zepa/discussions/28
  

- **Previous native binary assets published** for v2.13.0 (16 assets verified: Linux x86_64 /
  Windows x86_64 / macOS ARM64 archives with SHA-256 checksums, detached
  signatures, manifest and signed provenance; no macOS x64 archive).
  Clean-machine Linux verification passed 2026-12-24.

- **SDKs v0.3.0 live** — npm `@zepalang/sdk`, PyPI `zepa-sdk`, crates.io `zepa-sdk`, Go module `github.com/ZepaLang-Dev/zepa-sdk-go`. They wrap the `zepa` CLI and do not bundle the binary; install Zepa v2.14.0 first. Published 2026-12-31 to npm/PyPI/crates.io/Go proxy.

- **Package registry live (2026-12-28, 79 packages, validate registry CI green)** — static index at
  https://zepalang-dev.github.io/zepa-packages/index.json
  with 79 official live packages (validate registry CI green; listing does not mean every package is feature-complete) `test`/`json`/`log`/`sqlite`/`jwt`/`csv`/`http`/`math`/`datetime`/`validate` 0.1.0, `web` 0.3.0, `auth` 0.2.0 (79 live packages) (zero
  permissions, zero dependencies, SHA-256-checksummed; validate workflow
  green). Index is checksum-verified; maintainer signing
  (`index.json.asc`) is pending, so signature verification is not claimed.
  CLI `zepa search`/`info`/`add`/`remove`/`clean`/`publish --dry-run`
  batch is in the released v2.14.0 binary. Also: type inference, diagnostics parity, guest SQLite `db_*` builtins, and crypto `sha256`/`hmac`/`base64url` builtins (in v2.13.0).

- **Community:** good-first issues #37–#46 refreshed and batch #49–#58
  opened in hidecard/zepa; roadmap update in Discussion #28.

- The shipped CLI is still the Rust reference (`self_hosted=false`); Zepa
  building itself entirely is the next stage.

- Parser, type inference, typed IR, and diagnostics are being generalized
  beyond the certified corpus — conformance gates are landing step by step.

We say exactly what is proven and what is not. No inflated claims.

## Get involved

- 💬 Ask questions and share what you built in **Discussions**
- 🌱 Pick a **good first issue** (#37–#46, #49–#58 in hidecard/zepa) — docs, samples, and tests are perfect first contributions
- 📚 Improve the EN/MM lessons in [Zepa-Docs](https://github.com/ZepaLang-Dev/Zepa-Docs)
- 🧪 Add a sample project to zepa-samples
- 🐛 Report bugs with `zepa check --json` output attached

## Community rules

Be kind, be specific, show code. Myanmar and English are both welcome everywhere.


## Mega-7 update (2026-12-26)

## Current status (2026-12-31)
Zepa v2.14.0 is Latest (Linux + Windows archives with per-archive `.sha256`; macOS archive, signatures and release manifest pending). B4 evidence is partial: Linux+Windows CI #1396 (and #1401/#1402/#1404) 22/22; last full 3-platform evidence is CI #1303 on `6a471fa`; `self_hosted=false`. `http_serve` is on `master` for v2.15 and is not in v2.14.0. Registry: 79 live packages, `web` 0.3.0, `auth` 0.2.0. Studio: 88 registry entries (79 packages, `web` 0.3.0, `auth` 0.2.0), 18 examples, WASM pinned v2.14.0. VS Code extension: Marketplace v0.3.1 live. SDKs: v0.3.0 published (npm, PyPI, crates.io, Go proxy). Zepa Skills + MCP: v0.2.0 Latest (4 agent skills, 9 MCP tools) at [zepa-skills](https://github.com/ZepaLang-Dev/zepa-skills).

## Community, contributors and support

- **Roadmap:** [Discussion #28](https://github.com/hidecard/zepa/discussions/28)
- **Contributors:** 8 listed for hidecard/zepa — see [CONTRIBUTORS.md](https://github.com/hidecard/zepa/blob/master/CONTRIBUTORS.md)
- **Support:** [SUPPORT.md](https://github.com/hidecard/zepa/blob/master/SUPPORT.md) · **Contributing:** [CONTRIBUTING.md](https://github.com/hidecard/zepa/blob/master/CONTRIBUTING.md) · **Code of conduct:** [CODE_OF_CONDUCT.md](https://github.com/hidecard/zepa/blob/master/CODE_OF_CONDUCT.md)
- **Funding:** GitHub Sponsors profiles `ZepaLang-Dev` and `hidecard` are listed in [.github/FUNDING.yml](https://github.com/hidecard/zepa/blob/master/.github/FUNDING.yml); sponsorship approval may still be pending review.
