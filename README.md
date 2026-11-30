# New crates

Hourly lists of crates newly published to [crates.io](https://crates.io/),
taken from the [crates.io API](https://crates.io/api/v1/crates).
A GitHub Actions workflow runs every hour, fetches the crates published since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-crates-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-11-30 02:20 UTC

New crates published between 2026-11-30 01:18 UTC and 2026-11-30 02:20 UTC.

[Full CSV](data/new-crates-2026-11-30T02-20-39-702197Z.csv)

| Created (UTC) | Crate | Version | Downloads | Description |
| :------------ | :---- | :------ | --------: | :---------- |
| 2026-11-30 01:20:49 | [reef-test](https://crates.io/crates/reef-test) | 0.0.0 | 0 | Reserved for the reef framework (reef-rs). Not yet published. |
| 2026-11-30 01:21:12 | [diffctx-base](https://crates.io/crates/diffctx-base) | 2.0.0-rc.0 | 0 | The types, language tables, tokenizer and text helpers diffctx builds on: no gr… |
| 2026-11-30 01:21:17 | [diffctx-config](https://crates.io/crates/diffctx-config) | 2.0.0-rc.0 | 0 | The tunable parameters of diffctx as data: weights, limits, budgets, run modes,… |
| 2026-11-30 01:21:29 | [diffctx-snapshot](https://crates.io/crates/diffctx-snapshot) | 2.0.0-rc.0 | 0 | The reader of a repository state for diffctx: git, the working tree, admission,… |
| 2026-11-30 01:21:45 | [diffctx-facts](https://crates.io/crates/diffctx-facts) | 2.0.0-rc.0 | 0 | The facts layer of diffctx: a file's text into definitions, imports and referen… |
| 2026-11-30 01:21:57 | [diffctx-graph](https://crates.io/crates/diffctx-graph) | 2.0.0-rc.0 | 0 | The fragment graph of diffctx and what ranks it: files cut into fragments, the… |
| 2026-11-30 01:22:54 | [rexview-core](https://crates.io/crates/rexview-core) | 0.1.0-beta.1 | 0 | Git diffs, hunk ids, and walkthroughs for rexview, without any UI |
| 2026-11-30 01:23:03 | [rexview](https://crates.io/crates/rexview) | 0.1.0-beta.1 | 0 | A Codiff-style walkthrough diff viewer for Rex |
| 2026-11-30 01:26:20 | [diffctx-resolve](https://crates.io/crates/diffctx-resolve) | 2.0.0-rc.0 | 0 | The resolvers of diffctx: a name to its definition per language, with the bindi… |
| 2026-11-30 01:27:42 | [stdkit-jsonquery](https://crates.io/crates/stdkit-jsonquery) | 0.1.0 | 0 | JSON queries: JSONPath (RFC 9535) and JMESPath, on stdkit-json values. std only. |
| 2026-11-30 01:30:31 | [soundkit-avif](https://crates.io/crates/soundkit-avif) | 0.14.0 | 0 | Pure-Rust AVIF still-image encoder and decoder (rav1e + rusty_av1d + ISOBMFF/MI… |
| 2026-11-30 01:30:53 | [soundkit-raw](https://crates.io/crates/soundkit-raw) | 0.14.0 | 0 | Pure-Rust camera RAW decoder (DNG, CR2, CR3, NEF, ARW, RAF, ORF, RW2, PEF, SRW,… |
| 2026-11-30 01:32:03 | [fair-split](https://crates.io/crates/fair-split) | 0.1.1 | 0 | Dependency-light scaled-integer arithmetic, half-even rounding, largest-remaind… |
| 2026-11-30 01:32:12 | [arbor-tree](https://crates.io/crates/arbor-tree) | 0.1.0 | 0 | Database-free acyclic trees: in-memory forests, cycle guards, generic rollups,… |
| 2026-11-30 01:36:18 | [diffctx-occurrence](https://crates.io/crates/diffctx-occurrence) | 2.0.0-rc.0 | 0 | The occurrence accounting of diffctx: every spelling of a definition's names in… |
| 2026-11-30 01:37:41 | [stdkit-date](https://crates.io/crates/stdkit-date) | 0.1.0 | 0 | English natural-language dates and times ("tomorrow at 5pm", "3 days ago", "Jan… |
| 2026-11-30 01:37:43 | [gainsay-graph](https://crates.io/crates/gainsay-graph) | 0.1.0 | 0 | Property graph model and CREATE-script printer/parser for Gainsay |
| 2026-11-30 01:37:51 | [gainsay-parse](https://crates.io/crates/gainsay-parse) | 0.1.0 | 0 | Lexer, parser, AST and pretty-printer for the Gainsay Cypher subset |
| 2026-11-30 01:38:00 | [gainsay-exec](https://crates.io/crates/gainsay-exec) | 0.1.0 | 0 | In-memory executor for the Gainsay Cypher subset |
| 2026-11-30 01:38:07 | [gainsay-gen](https://crates.io/crates/gainsay-gen) | 0.1.0 | 0 | Schema inference and random/exhaustive graph generation for Gainsay |
| 2026-11-30 01:38:10 | [gainsay-diff](https://crates.io/crates/gainsay-diff) | 0.1.0 | 0 | Result comparison and mismatch classification for Gainsay |
| 2026-11-30 01:40:53 | [hinny-names](https://crates.io/crates/hinny-names) | 0.1.0 | 0 | Hinny names: names of everything under a folder in a memory-mapped column store… |
| 2026-11-30 01:41:05 | [soundkit-mp3](https://crates.io/crates/soundkit-mp3) | 0.14.0 | 0 | Pure-Rust MPEG Layer III (MP3) decoder for SoundKit with optional LAME encoding. |
| 2026-11-30 01:41:18 | [gadk-memory-bigquery](https://crates.io/crates/gadk-memory-bigquery) | 0.5.33 | 0 | Long-term memory for gadk agents in BigQuery, searched with embeddings and VECT… |
| 2026-11-30 01:41:23 | [hinny-json](https://crates.io/crates/hinny-json) | 0.4.0 | 0 | hinny's JSON forms of schemas, documents, changes, queries, filters and results… |
| 2026-11-30 01:41:36 | [hinny-replica](https://crates.io/crates/hinny-replica) | 0.4.0 | 0 | A read-only copy of a hinny-server's namespaces, kept current over HTTP, querie… |
| 2026-11-30 01:42:11 | [hinny-server](https://crates.io/crates/hinny-server) | 0.4.0 | 0 | Serves a hinny database directory over HTTP, in the JSON of the C interface |
| 2026-11-30 01:42:44 | [gainsay-shrink](https://crates.io/crates/gainsay-shrink) | 0.1.0 | 0 | Counterexample graph minimizer for Gainsay |
| 2026-11-30 01:45:46 | [gif-to-livephoto](https://crates.io/crates/gif-to-livephoto) | 0.1.0 | 0 | Convert animated GIFs into iPhone-compatible Live Photo packages (.livp) |
| 2026-11-30 01:46:19 | [diffctx-select](https://crates.io/crates/diffctx-select) | 2.0.0-rc.0 | 0 | The budgeted selection of diffctx: the utility of a fragment, the greedy that f… |
| 2026-11-30 01:46:53 | [livephoto-to-photo](https://crates.io/crates/livephoto-to-photo) | 0.1.0 | 0 | Extract a still JPEG from Apple Live Photos (HEIC, MOV/MP4, LIVP) |
| 2026-11-30 01:47:40 | [stdkit-split](https://crates.io/crates/stdkit-split) | 0.1.0 | 0 | Text splitting for RAG: langchain-compatible character / recursive / language /… |
| 2026-11-30 01:47:56 | [livephoto-to-gif](https://crates.io/crates/livephoto-to-gif) | 0.1.0 | 0 | Convert Live Photo videos (.mov, .mp4) and .livp containers into animated GIFs… |
| 2026-11-30 01:50:13 | [rgflux](https://crates.io/crates/rgflux) | 0.3.0 | 0 | Rare-event kinetics over rgsaddle and rgmin: PAFI, OH-TST, hyperplane sampling,… |
| 2026-11-30 01:53:46 | [gainsay-core](https://crates.io/crates/gainsay-core) | 0.1.0 | 0 | Search loop, config and public API for Gainsay |
| 2026-11-30 01:56:12 | [soundkit-alac](https://crates.io/crates/soundkit-alac) | 0.14.0 | 0 | In-tree pure Rust ALAC decoder for SoundKit. |
| 2026-11-30 01:56:18 | [diffctx-answer](https://crates.io/crates/diffctx-answer) | 2.0.0-rc.0 | 0 | What a diffctx run says: the Answer document and its renderings, the impact and… |
| 2026-11-30 01:57:39 | [stdkit-charset](https://crates.io/crates/stdkit-charset) | 0.1.0 | 0 | Character encoding detection (BOM, UTF-8/16/32, single-byte and CJK legacy enco… |
| 2026-11-30 02:00:15 | [agent-hub-runtime](https://crates.io/crates/agent-hub-runtime) | 0.6.0 | 0 | AgentHub desktop and companion CLI runtime for Tauri applications |
| 2026-11-30 02:00:23 | [agent-hub-workbench](https://crates.io/crates/agent-hub-workbench) | 0.6.0 | 0 | Precompiled AgentHub workbench assets for GitLab and Herdr products |
| 2026-11-30 02:02:36 | [gainsay-cli](https://crates.io/crates/gainsay-cli) | 0.1.0 | 0 | gainsay command line interface |
| 2026-11-30 02:04:56 | [dc-connect](https://crates.io/crates/dc-connect) | 0.50.0 | 0 | Connect protocol over WebRTC DataChannels: envelope codec, stream multiplexer,… |
| 2026-11-30 02:05:00 | [prezet](https://crates.io/crates/prezet) | 0.1.0 | 0 | Typed collections of MDX pages for Laravel Rust applications |
| 2026-11-30 02:05:19 | [dc-connect-ffi](https://crates.io/crates/dc-connect-ffi) | 0.50.0 | 0 | C ABI over the dc-connect core (Connect envelope codec + stream mux): the share… |
| 2026-11-30 02:05:19 | [plugmatica-manifest](https://crates.io/crates/plugmatica-manifest) | 0.1.0 | 0 | Canonical Plugmatica plugin package manifest types, validation and metadata. |
| 2026-11-30 02:05:25 | [dc-connect-wasm](https://crates.io/crates/dc-connect-wasm) | 0.50.0 | 0 | The dc-connect core compiled to wasm32 for browser shims: Connect envelope code… |
| 2026-11-30 02:09:56 | [soundkit-speex](https://crates.io/crates/soundkit-speex) | 0.14.0 | 0 | Pure Rust Ogg Speex decoder wrapper for soundkit. |
| 2026-11-30 02:11:45 | [ferrocad_occt_cxx](https://crates.io/crates/ferrocad_occt_cxx) | 0.3.0 | 0 | FerroCAD fork of the opencascade-sys bindings to the OpenCASCADE CAD kernel (OC… |
| 2026-11-30 02:16:39 | [rolldown_plugin_inject](https://crates.io/crates/rolldown_plugin_inject) | 0.0.0 | 0 | Rolldown plugin for injecting imports of global variables |

## Data source

Data comes from the [crates.io API](https://crates.io/api/v1/crates).
crates.io is the Rust community's crate registry, operated by the
[Rust Foundation](https://foundation.rust-lang.org/). Crate metadata is
provided by the crate authors and is typically available under the license
stated in each crate's manifest (commonly MIT or Apache-2.0).
