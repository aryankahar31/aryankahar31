<a href="https://aryankahar31.xyz">
  <img src="./assets/hero.svg" width="100%" alt="Aryan Kahar — systems programming, Rust, developer tools, AI infrastructure" />
</a>

<p align="center">
  <samp>
    <a href="https://aryankahar31.xyz">portfolio</a> &nbsp;·&nbsp;
    <a href="https://github.com/aryankahar31">github</a> &nbsp;·&nbsp;
    <a href="https://www.linkedin.com/in/aryan-kahar-4b5370246/">linkedin</a> &nbsp;·&nbsp;
    <a href="https://x.com/aryankahar31">x</a> &nbsp;·&nbsp;
    <a href="mailto:aryankahar.business@gmail.com">email</a>
  </samp>
</p>

---

## About

I build developer tools and backend systems that stay fast under real constraints. My focus is systems programming in Rust, runtime and toolchain infrastructure, and the unglamorous work that makes software reliable: version resolution, caching, isolation, packaging, and failure handling.

I'm a Computer Science student in Mumbai and co-founder at ALIENXCODE, working across Rust, Python, and TypeScript. I care about clear interfaces, reproducible environments, and shipping software people can actually install.

## Currently Building

**[Runx](https://github.com/aryankahar31/runx)** — a universal project launcher with portable runtimes. Available through crates.io, npm, Homebrew, and direct binaries.

**AlienX** — AI-powered conversational intelligence and workflow automation. Currently in private development.

## Selected Work

### [Runx](https://github.com/aryankahar31/runx) <sub>`RUST` · `CLI` · `v0.7.3`</sub>

A universal project launcher with portable runtimes. Runx detects the versions a project already declares, verifies downloads with SHA-256, caches them in `~/.runx`, and runs every command with an isolated `PATH` — no global Node, Python, Go, Bun, Deno, or Java installs.

```console
$ runx dev
No runx.toml found — detected from project files:
  node 20.11.0 (from .nvmrc)
Using cached node 20.11.0 at ~/.runx/runtimes/node/20.11.0
Running `npm run dev`
```

[source](https://github.com/aryankahar31/runx) · [site](https://runx-cli.vercel.app/) · [releases](https://github.com/aryankahar31/runx/releases) · [install](https://github.com/aryankahar31/runx#quick-start)

### AlienX <sub>`PRIVATE` · `IN DEVELOPMENT`</sub>

AI-powered conversational intelligence and workflow automation: tool-using agents, retrieval, and voice/text interfaces for operational tasks. Repository is private.

### [AlienXFile V2](https://github.com/aryankahar31/AlienXFileV2) <sub>`PYTHON` · `FLASK` · `POSTGRESQL`</sub>

Ephemeral file and text sharing with short codes, expiring links, QR codes, private blob storage, and a stateless MCP endpoint so AI clients can create and read shares. [live](https://alienxfilev2.onrender.com/)

### [OneX](https://github.com/aryankahar31/onex) <sub>`KOTLIN` · `JETPACK COMPOSE` · `ANDROID`</sub>

A native Android time-visualization app that turns a life into a grid of dots, with live wallpapers, home-screen widgets, and habit tracking.

### [Dynamic Programming Visualizer](https://github.com/aryankahar31/dynamic-programming-visualizer) <sub>`REACT` · `TYPESCRIPT` · `D3`</sub>

An interactive engine for recursion, memoization, and tabulation, with a navigable D3 tree, playback controls, and live complexity comparisons. [live](https://dynamic-programming-visualizer-iota.vercel.app/)

### [AlienX Power Chat](https://github.com/aryankahar31/alienx-power-chat) <sub>`WEBRTC` · `PEERJS` · `JAVASCRIPT`</sub>

Serverless peer-to-peer chat with encrypted WebRTC transport, file sharing, voice notes, typing indicators, and no backend or database.

More experiments on [GitHub](https://github.com/aryankahar31?tab=repositories).

## Engineering & Open Source

**Release engineering for Runx** — [v0.7.3](https://github.com/aryankahar31/runx/releases/tag/v0.7.3) ships five platform archives built from a cross-compiled CI matrix, each with a SHA-256 checksum and a keyless [Sigstore](https://github.com/aryankahar31/runx/blob/main/.github/workflows/release.yml) cosign bundle, plus a signed combined `SHA256SUMS` manifest. Published to [GitHub Releases](https://github.com/aryankahar31/runx/releases), [crates.io](https://crates.io/crates/runx-launcher), [npm](https://www.npmjs.com/package/runx-launcher), and a [Homebrew tap](https://github.com/aryankahar31/homebrew-tap).

**Merged upstream — [Meshery](https://github.com/meshery/meshery) (CNCF)** — [PR #27106](https://github.com/meshery/meshery/pull/27106) fixed the Local Provider dropping environment metadata on create, with a regression test covering the persistence path.

**Bugs found and reported upstream** — defects I reproduced and reported with root-cause analysis in [Meshery #27113](https://github.com/meshery/meshery/issues/27113) (success returned for status updates to nonexistent events), [Pydantic #14708](https://github.com/pydantic/pydantic/issues/14708) (dict key pattern constraints omitted from generated JSON Schema), and [Helm #33204](https://github.com/helm/helm/issues/33204) (release query succeeds silently when every matching Secret fails to decode).

**Open upstream work** — [Meshery PR #27169](https://github.com/meshery/meshery/pull/27169) makes bulk event-status updates report not-found instead of a false success; CI green, awaiting maintainer review. [Runx on Up For Grabs](https://github.com/up-for-grabs/up-for-grabs.net/pull/6964) is submitted and pending.

**Contributor onboarding** — Runx is listed on [CodeTriage](https://www.codetriage.com/aryankahar31/runx) with scoped `good first issue` and `help wanted` entries: [#89](https://github.com/aryankahar31/runx/issues/89) (contributor quickstart), [#90](https://github.com/aryankahar31/runx/issues/90) (CRLF in `SHA256SUMS` breaks `shasum -c` on Windows archives), [#93](https://github.com/aryankahar31/runx/issues/93) (missing hint for misplaced `--locked`).

**Hackathons** — participated in [ETHGlobal Mumbai 2026](https://ethglobal.com/events/mumbai) and the Paytm Build for India AI Hackathon, Mumbai ([participation certificate](https://devsemble.com/certificate/PAYTMBUI-BE4B985B83)).

## Stack

**Systems & languages** — `Rust` · `Python` · `TypeScript` · `JavaScript` · `C++` · `Kotlin` · `SQL`

**Backend & data** — `Flask` · `Node.js` · `PostgreSQL` · `SQLite` · `REST` · `WebRTC`

**Frontend & mobile** — `React` · `Tailwind CSS` · `D3` · `Vite` · `Jetpack Compose`

**Runtime & delivery** — `Linux` · `Docker` · `GitHub Actions` · `Nix` · `Homebrew` · `crates.io` · `npm`

**AI & automation** — `LLM integration` · `RAG` · `MCP` · `agentic workflows` · `Whisper`

## Focus

- **Runtime internals** — version resolution, caching, isolation, and reproducible environments.
- **Backend systems** — APIs, data modeling, failure handling, and operational simplicity.
- **Developer experience** — CLI design, install paths, packaging, and documentation.
- **AI infrastructure** — tool-using agents, retrieval, MCP, and local-first automation.

## Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/aryankahar31/aryankahar31/output/snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/aryankahar31/aryankahar31/output/snake-light.svg" />
    <img src="https://raw.githubusercontent.com/aryankahar31/aryankahar31/output/snake-light.svg" width="100%" alt="GitHub contribution graph being eaten by a snake" />
  </picture>
</p>

## Contact

<p align="center">
  <samp>
    <a href="mailto:aryankahar.business@gmail.com">aryankahar.business@gmail.com</a> &nbsp;·&nbsp;
    <a href="https://aryankahar31.xyz">portfolio</a> &nbsp;·&nbsp;
    <a href="https://www.linkedin.com/in/aryan-kahar-4b5370246/">linkedin</a> &nbsp;·&nbsp;
    <a href="https://x.com/aryankahar31">x</a> &nbsp;·&nbsp;
    <a href="https://instagram.com/aryankahar31">instagram</a>
  </samp>
</p>

<p align="center">
  <sub>Mumbai, India · IST (UTC+5:30) · Open to systems, backend, and AI infrastructure roles.</sub>
</p>
