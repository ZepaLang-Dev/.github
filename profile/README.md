# ZepaLang ⚡

**Build boldly. Learn clearly.**

Zepa is a simple AI-native programming language for writing, checking, and safely running AI-agent and backend applications — and building them as native binaries.

> မြန်မာလို: Zepa သည် AI agent နှင့် backend application များကို ရိုးရိုးရှင်းရှင်း ရေးသား၊ စစ်ဆေး၊ လုံခြုံစွာ run ပြီး native binary အဖြစ် ထုတ်နိုင်ရန် ဖန်တီးထားသော language ဖြစ်သည်။

## Start here

| I want to… | Go to |
|---|---|
| Learn Zepa step by step (EN/MM lessons) | [ZEPA-Docs](https://github.com/ZepaLang-Dev/Zepa-Docs) |
| Try Zepa in browser (playground/templates/registry — 18 examples, 79 registry packages, install with `zepa add`; browser Playground runs the real Zepa evaluator compiled to WebAssembly (WASM compiler), subset fallback if WASM fails to load) | [Zepa Studio](https://zepalang-dev.github.io/zepa-studio/) ([repo](https://github.com/ZepaLang-Dev/zepa-studio)) |
| See real sample programs | [zepa-samples](https://github.com/ZepaLang-Dev/zepa-samples) |
| Start an API project | [zepa-starter](https://github.com/ZepaLang-Dev/zepa-starter) |
| Find packages | [zepa-packages](https://github.com/ZepaLang-Dev/zepa-packages) — registry live: `test`/`json`/`log`/`sqlite`/`jwt`/`csv`/`http`/`math`/`time`/`validation` 0.1.0 (79 live packages) ([index](https://zepalang-dev.github.io/zepa-packages/index.json)) |
| Editor highlighting / grammar | [zepa-grammar](https://github.com/ZepaLang-Dev/zepa-grammar) |
| Get Zepa support in VS Code | [ZepaLang for VS Code (Marketplace)](https://marketplace.visualstudio.com/items?itemName=ArkarYan.zaplang-support) |
| Language source + releases | [hidecard/zepa](https://github.com/hidecard/zepa) |

## Hello, Zepa

```zepa
fn main():
    say "Hello, Zepa!"
```


     
     
## Status (honest)

- **v2.13.0 — Parser Host, Registry, AI-Native SDK (published 2026-12-26, tag on `f18556d`)**
  CI #1285 on `f18556d` finished 15 passed / 0 failed / 1 cancelled / 2 skipped —
  the macOS runner job was cancelled before a runner was acquired, so this is
  **not full green** and is not claimed as macOS CI-green. `self_hosted: false`.
  Release: https://github.com/hidecard/zepa/releases/tag/v2.13.0
  Roadmap: https://github.com/hidecard/zepa/discussions/28
  

- **Native binary assets published** for v2.13.0 (16 assets verified: Linux x86_64 /
  Windows x86_64 / macOS ARM64 archives with SHA-256 checksums, detached
  signatures, manifest and signed provenance; no macOS x64 archive).
  Clean-machine Linux verification passed 2026-12-24.

- **SDKs v0.2.0 live** — npm `@zepalang/sdk`, PyPI `zepa-sdk`, crates.io
  `zepa-sdk`, Go module `github.com/ZepaLang-Dev/zepa-sdk-go`. They wrap
  the `zepa` CLI and do not bundle the binary; install Zepa v2.13.0 first.

- **Package registry live (2026-12-28, 79 packages, validate registry CI green)** — static index at
  https://zepalang-dev.github.io/zepa-packages/index.json
  with 79 official live packages (validate registry CI green; listing does not mean every package is feature-complete) `test`/`json`/`log`/`sqlite`/`jwt`/`csv`/`http`/`math`/`time`/`validation` 0.1.0 (79 live packages) (zero
  permissions, zero dependencies, SHA-256-checksummed; validate workflow
  green). Index is checksum-verified; maintainer signing
  (`index.json.asc`) is pending, so signature verification is not claimed.
  CLI `zepa search`/`info`/`add`/`remove`/`clean`/`publish --dry-run`
  batch is in v2.13.0 (mega-2, `612cab0`), in the released v2.13.0 binary — a next release is needed. Also on master in `612cab0`: type inference, diagnostics parity, guest SQLite `db_*` builtins, and crypto `sha256`/`hmac`/`base64url` builtins (in v2.13.0).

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
- 📚 Improve the EN/MM lessons in ZEPA-Docs
- 🧪 Add a sample project to zepa-samples
- 🐛 Report bugs with `zepa check --json` output attached

## Community rules

Be kind, be specific, show code. Myanmar and English are both welcome everywhere.


## Mega-7 update (2026-12-26)

- **Mega-7 landed on hidecard/zepa master `369e736`** — parser diagnostics + next-19 registry/cache/examples/diagnostics/selfhost in one combined commit. Claimed Rust tests **426** (412 verified in CI #1287 Rust job); full-evidence CI dispatched on final head to verify — 426 not CI-verified yet, overall CI not claimed full-green. `self_hosted=false`.

## Current status (2026-12-27)

Zepa is on the v2.13.0 release line. Master in [hidecard/zepa](https://github.com/hidecard/zepa) now includes the B4 seed-try fix + mega-8, mega-9 self-host M1, the while-else fixture fix, and the seed CLI usage fix. Honest CI status: the last fully green scheduled run was #1303 (2026-12-26), which predates those changes; runs #1305-#1308 did not pass, so the newer test claims are not yet CI-verified. B4 certification remains the acceptance contract earned under the former Zap name; post-rename evidence is being re-earned in CI.

## Community, contributors and support

- **Roadmap:** [Discussion #28](https://github.com/hidecard/zepa/discussions/28)
- **Contributors:** 8 listed for hidecard/zepa — see [CONTRIBUTORS.md](https://github.com/hidecard/zepa/blob/master/CONTRIBUTORS.md)
- **Support:** [SUPPORT.md](https://github.com/hidecard/zepa/blob/master/SUPPORT.md) · **Contributing:** [CONTRIBUTING.md](https://github.com/hidecard/zepa/blob/master/CONTRIBUTING.md) · **Code of conduct:** [CODE_OF_CONDUCT.md](https://github.com/hidecard/zepa/blob/master/CODE_OF_CONDUCT.md)
- **Funding:** GitHub Sponsors profiles `ZepaLang-Dev` and `hidecard` are listed in [.github/FUNDING.yml](https://github.com/hidecard/zepa/blob/master/.github/FUNDING.yml); sponsorship approval may still be pending review.
