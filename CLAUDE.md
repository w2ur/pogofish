# CLAUDE.md — pogofish

## Project Overview

Pogofish is a browser-based Pogo board game with AI opponents trained via AlphaZero reinforcement learning. Single Rust engine compiled to both native (training, solver, CLI) and WASM (web app), eliminating the prior Python/TypeScript engine-drift risk. The project explores multiple losing-condition rule variants (LC1/LC2/LC3) through staged RL experiments. All inference runs client-side via ONNX Runtime Web — zero backend.

## Tech Stack

### Rust workspace (`crates/`)
- Rust 1.88+ (stable toolchain; 1.88 is the floor of the locked dependencies)
- `pogofish-engine` — Game rules, state, legal moves, rulesets (`Uncapped`, LC1/LC2/LC3, LC1Draw; `RuleSet` parses and prints `uncapped`, `lc1-N`, `lc1d-N`, …)
- `pogofish-infer` — Pure-Rust inference (no libtorch): input features, action indexing, MLP forward pass reading exported `.pfw` weights (and the TD value net's `.pfv`), and the neural MCTS shared with training (`Evaluator` trait), the `v4bench` binary (one protocol for every player), `v5game` (the game shown for a stage in round 5)
- `pogofish-search` — Minimax (alpha-beta + TT), MCTS (PUCT), checkpointer, scripted `random`/`greedy` players (seeded, no dependency), the retrograde solver of the uncapped game (`retro.rs`, binary `retro`), the tabular value learner (`qtab.rs`, binary `qtrain`, no libtorch)
- `pogofish-train` — AlphaZero training (tch-rs/libtorch, no gating, exact resume), self-play, TD(λ) value learning (`td_train`), `export_td`, `arena` evaluation binary
- `pogofish-cli` — Terminal game (crossterm) against the bundled net: colour, level (simulations), hint, the AI's estimate, undo, saved game records; game logic in `session.rs`, key handling tested headless in `app.rs`
- `pogofish-wasm` — wasm-bindgen wrappers for browser use

### Figures (`figures/`)
- TypeScript + Vite library mode: the `<pogo-…>` custom elements of an article page; `src/engine.ts` is the only module that talks to the committed `wasm-pkg/` build, and it maps game A (a `null` rule set) to the WASM's `"Uncapped"` because passing null poisons the instance
- Each element is its own chunk, defined lazily: the entry (`src/index.ts`) holds only the tag list (`src/manifest.ts`), one loader per tag (`src/registry.ts`) and the lazy-definition logic. Never import an element module statically from the entry; adding an element is the checklist in `docs/development.md`
- Every user-facing string lives in `src/kit/strings.ts`, in French and English; red (`--pogo-red`) means the Red side on a board and, in a data figure, the one signal its legend names; never a control (the hub's `DESIGN.md`, C16)
- Export mode (`src/kit/export.ts`, the `export` attribute) draws a figure for a picture: no transport, nothing that plays by itself, its steps and their beats offered to `tools/article-visuals/figures-export.mjs`; a step that changes on timers of its own must declare them as the Stepper's `beats` (`docs/development.md`)
- `figures/budget.json` is the ledger of size caps (JS and data files), each with its reason; raising one needs that reason, never a silent edit

### Web app (`app/`)
- Vite
- React 19
- TypeScript
- Tailwind CSS v4
- ONNX Runtime Web (client-side inference)
- Rust WASM engine (via `pogofish-wasm`)

### Tools (`tools/`)
- Python 3.11+ — ONNX export sidecar (`export_onnx.py`), Elo ladder, TD curve and checkpoint-ladder plots (`plot_ladder.py`, `plot_td_curve.py`, `plot_az_ladder.py`), the repetition-outcome criteria (`repetition_outcome.py`, over the arena reports `scripts/v3-eval.sh` writes); round 5's tables and curve data (`v5_table.py`); PEP 723: `uv run`
- Node.js — ONNX verification (`verify_onnx.js`)

## User-Facing Language

Bilingual FR/EN.

## Development

### Rust workspace
```bash
cargo check --workspace       # type check all crates
cargo test --workspace        # run all tests
cargo build --release -p pogofish-cli --bin pogofish   # CLI game
cargo build --release -p pogofish-train --bin train     # training binary
```

`.cargo/config.toml` sets `CXXFLAGS=-Wno-invalid-specialization`: torch-sys 0.17's libtorch
headers specialise `std::is_arithmetic`, which Apple clang 21 (current Xcode) rejects, so a clean
`cargo check --workspace` fails in torch-sys's build script without it. Keep it until torch-sys moves on.

### CLI game
```bash
# Play the bundled AlphaZero net (crates/cli/assets/az-lc1-s1.pfw) under lc1-2.
# No libtorch needed: inference is pure Rust (pogofish-infer).
cargo run --release -p pogofish-cli -- --colour red --level normal   # --help for all options
# Arrow keys navigate, Enter selects, 1/2/3 piece count, Esc cancels,
# h hint, u undo (your move and the AI's reply), Shift+R redo, q quit.
# Finished games are saved as JSON in ~/.pogofish/games (--no-save to disable).
cargo install --path crates/cli     # self-contained binary `pogofish` (net embedded)
```
Release binaries (macOS arm64/x86_64): push a tag `cli-vX.Y.Z`; `.github/workflows/release-cli.yml`
tests, builds and attaches them to a GitHub release. It runs on nothing else.

### Measuring the game
```bash
# Uncapped games between random/greedy players; refuses to run if its own
# falsification check fails. Unfinished games (safety limit) are never draws.
cargo run --release -p pogofish-search --bin measure -- --games 20000 --seed 1 --out docs/experiments/v2-measure.json
```

### Evaluating players (arena)
```bash
# Every pair of players: colours swapped over random openings, score with a
# 95% CI, distinct games and distinct positions after the opening.
# Players: random, greedy, first-legal, mcts-uniform:SIMS, net:PATH[:SIMS[:ARCH]]
./target/release/arena uncapped greedy random net:models/uncapped/model_best.pt:100 \
  --pairs 200 --opening 4 --seed 1 --out arena.json
```
Rate players from arena reports (Bradley–Terry, 95% CI) and plot:
```bash
cargo run --release -p pogofish-search --bin ladder -- arena.json --anchor random --out ladder.json
uv run tools/plot_ladder.py ladder.json ladder.png
```
Evaluate with `arena` or `v4bench`; the round-1 `tournament` binary has no colour-swapped
openings, no CI and counts truncations as draws.

### v4 bench
```bash
# One player, two measures, no libtorch: value kept on round 3's held-out sample of the
# solved table (10,000 won + 10,000 drawn, sample seed 31, positions without history) and
# score vs greedy under lc1-2 (1,000 colour-swapped pairs, 4-ply openings, seed 404).
# Controls run first (oracle, anti-oracle, random vs round 3); a failure is exit 2, no JSON.
# Players: random, greedy, greedy-2ply, table, net:PFW[:SIMS] (100; 0 = policy argmax),
# td:PFV (a TD value net, one ply: exact result if the move ends the game, else -V(next)),
# qtab:V.BIN (the tabular learner, same one-ply rule; its JSON adds keep_visited and coverage)
cargo build --release -p pogofish-infer --bin v4bench
./target/release/v4bench models/v3-solve net:crates/cli/assets/az-lc1-s1.pfw --out bench.json
```
`--sample-cap N` scores the player on N positions per class (a pilot; the controls keep the
full sample). `--opponent random` plays the bench's `random` player (takes a win, avoids an
immediate loss) instead of greedy. See `docs/experiments/v4-evaluation.md`.

### Tabular value learner
```bash
# One V per position of the published game (931 MB dense f32 + a visited bitset, in
# models/v4-qtab-sN/), Q-learning in afterstate form under lc1-2, epsilon-greedy 1.0 -> 0.05.
# Resumable: Ctrl+C saves at the next game boundary (exit 130), rerun to resume, bit-identical;
# a finished run is a no-op. One run at a time on the 8 GB Mac. Each save keeps the previous
# generation in prev/ (resumed from if a save is cut), so a run takes up to twice 931 MB on disk.
cargo build --release -p pogofish-search --bin qtrain
./target/release/qtrain models/v4-qtab-s1 --games 500000 --seed 1
./target/release/v4bench models/v3-solve qtab:models/v4-qtab-s1/v.bin --out qtab.json
```
`--snapshot-at G1,G2,…` copies the run into `<run>/snapshots/g<games>/` (960 MB each) when it
has played exactly that many games (0 = before the first); a write only, the run is unchanged.

### TD(λ) value learning
```bash
# Resumable: Ctrl+C saves (exit 130), rerun to resume, or raise --iterations to extend;
# see docs/experiments/v2-td.md
./target/release/td_train models/td-mr-s1 --iterations 1000 --temp-decay 1000 --eval-every 50 \
  --eval-pairs 200 --lambda 0.7 --lr 0.1 --seed 1
# In the arena: td:models/td-mr-s1/weights.pt[:128x64]
# For the v4 bench (pure Rust, no libtorch at bench time): export, then td:PFV. Features and
# hidden sizes come from the run's config.json; refuses to write unless the copy matches the
# checkpoint within 1e-5 on 100 positions.
DYLD_LIBRARY_PATH=$(find target/release/build -path "*/torch-sys-*/out/libtorch/libtorch/lib" | head -1) \
  ./target/release/export_td models/v4-td-lc1-s1/weights.pt models/v4-td-lc1-s1/td.pfv
./target/release/v4bench models/v3-solve td:models/v4-td-lc1-s1/td.pfv --out td.json
```

### Training
```bash
# Requires libtorch — tch-rs downloads it automatically during build.
# At runtime, set DYLD_LIBRARY_PATH to the downloaded libtorch lib dir:
DYLD_LIBRARY_PATH=$(find target/release/build -path "*/torch-sys-*/out/libtorch/libtorch/lib" | head -1) \
  ./target/release/train models/az-s1 --features mover-relative --seed 1

# The features must carry what the ruleset reads (encoding::Features::suffice_for):
# any for uncapped, mover-relative-repetition for lc1; lc2/lc3 are refused
# (move count; docs/experiments/v1-verdict.md defect 3). Under lc1 the input is
# still not a complete Markov state (it omits which other positions were seen);
# the search is exact, and train prints a note saying so.
# Resumable: Ctrl+C stops at the next game boundary; rerun the same command to
# resume (or raise --iterations to extend). A resumed run is bit-identical to an
# uninterrupted one (weights, momentum, replay buffer, counters, generator).
# No gating: every --checkpoint-every checkpoint is kept, to be rated with arena/ladder.
# A fresh run (train or td_train) with --checkpoint-every > 0 also saves its seeded
# initialisation as checkpoints/iter_00000.pt (the stage before any game).
```

### Learning curves for the video (round 5)
```bash
# Every stage (0-100 % of each budget) of the tabular learner, TD and AlphaZero on seeds 1-3,
# through v4bench and v5game; docs/experiments/v5-video.md (pre-registration and results).
scripts/v5-eval.sh qtab|td|az SEED      # after the training commands of v5-video.md
./target/release/v5game net:PFW:100 --out game.json   # game 0 of v4bench's arena, the player as White
# Addendum 2 (mosaics, puzzles), seed 1: scripts/v5-video.sh runs both binaries at every stage.
./target/release/v5mosaic models/v3-solve net:PFW:100 --out m.json   # bench's first 50 pairs, each move judged by the table
./target/release/v5puzzles docs/experiments/v3-solve/answers.json models/v3-solve net:PFW --out p.json
uv run tools/v5_table.py                # docs/experiments/v5/table.md and curves.json
```
`v5mosaic` replays the bench's own games (`arena::pair_games`, same generator streams);
`--opponent random` and `--pairs N` (≤ 1,000). `v5puzzles` refuses to run unless the solved
table confirms each puzzle's key move as the only winning one.
`v5game` writes the moves from the initial position as `[from_cell, num_pieces, to_cell]`
triples, the format `tools/article-visuals/sequence.mjs` replays. Where `download.pytorch.org`
is unreachable (the cloud sessions), build against the PyPI `torch==2.4.0` wheel with
`LIBTORCH_USE_PYTORCH=1` and its `torch/lib` on the library path.

### Solving the uncapped game (retrograde)
```bash
# Table: one u16 per position (466 MB), in models/v3-solve/ (gitignored). See docs/experiments/v3-solve.md.
R=./target/release/retro; D=models/v3-solve; O=docs/experiments/v3-solve
$R reach $D                  # reachable set from the start
$R solve $D                  # resumable: Ctrl+C saves at the next level, rerun to resume
$R check $D --out $O/check.json      # consistency, symmetry, negamax, corrupted entries
$R answers $D --out $O/answers.json  # start value, first moves, counts, structure, principles, puzzles
cargo run --release -p pogofish-infer --example retro_net -- $D --games 400 --seed 1 --out $O/net.json
```
The round-1 `solve` binary (depth-limited minimax) is invalidated (`v1-verdict.md`); use `retro`.

### `lc1-2` on the draw graph (round 3)
```bash
# Reads the solved uncapped table of docs/experiments/v3-solve.md; see v3-lc1-solve.md
# (the root is not solved: the counts search does not finish on the hard components).
cargo build --release -p pogofish-search --bin lc1solve
./target/release/lc1solve graph models/v3-solve/table.bin --out graph.json   # also: exits, probe, deepen, pilot, dump
```

### Exporting a net for the terminal game
```bash
# Checks the pure-Rust copy against the checkpoint (1e-5 on 100 positions) before writing.
./target/release/export_weights models/az-lc1-s1/checkpoints/iter_00200.pt crates/cli/assets/az-lc1-s1.pfw
```

### WASM build
```bash
wasm-pack build crates/wasm --target web --out-dir ../../wasm-pkg
# Without wasm-pack (same output): cargo build --release -p pogofish-wasm
# --target wasm32-unknown-unknown, then wasm-bindgen 0.2.118 --target web
# --out-dir wasm-pkg, then wasm-opt -O on pogofish_wasm_bg.wasm.
```

### ONNX export
```bash
# --features must be the run's config.json `features` (input size 109/126/127).
uv run --with-requirements tools/requirements.txt \
  python tools/export_onnx.py models/az-lc1-s1/checkpoints/iter_00200.pt \
  app/public/models/lc1-2/az-lc1-s1.onnx --arch mlp_small --features mover-relative-repetition
# Parity fixture (Rust outputs on 100 lc1-2 positions) for app/src/ai/parity.test.ts:
cargo run --release -p pogofish-infer --example parity_fixture -- \
  crates/cli/assets/az-lc1-s1.pfw app/src/ai/parity-lc1-2.json
```
The site's lc1-2 opponent is the same net as the terminal game (`az-lc1-s1`, iteration
200); its input is encoded by the WASM engine (`encode_features`), never in TypeScript.
ONNX files are cached CacheFirst for a year by the service worker: a new net needs a
new file name, never an overwrite. The round-1 `lc1-2/alphazero.onnx` is kept, unused.

### Web app
```bash
cd app
npm install
npm run dev        # dev server
npm run build      # production build (tsc → vite → prerender; see below)
npx vitest run     # run tests
npm run build:board  # board-only build → app/dist-board/
```

### Board-only build (formerly for the hub)

A second Vite entry, `app/board.html` + `app/src/board/`, built by `vite.board.config.ts` (base `/pogofish/`, no PWA, `publicDir: false`) into `app/dist-board/` (git-ignored). The hub no longer copies `dist-board/` (it deleted its `public/pogofish/` on 2026-11-21), so nothing consumes it today. It is the human vs the round-2 net under `lc1-2` only; the output must contain exactly one `.onnx` (`find dist-board -name '*.onnx'`; `dist/` has five) and no minimax table.

- Every asset URL goes through `assetUrl()` (`src/ai/assets.ts`, `import.meta.env.BASE_URL`): never write a literal `/ort/` or `/models/`, the main SPA (base `/`) and this build (base `/pogofish/`) share the code.
- The config aliases `onnxruntime-web` to `onnxruntime-web/wasm`: the default entry probes for the JSEP wasm, which this build does not ship (a 404 in the console).
- `?lang` / `?theme` and the host's theme `message` are parsed in `src/board/embed.ts`; a message counts only from `location.origin` and only as exactly `{ pogofishTheme: 'light' | 'dark' }`. Colours are CSS custom properties keyed on `<html data-theme>` in `src/board/board.css`, valued from the hub's tokens.
- Opened directly (`window.top === window`), the board shows a link to the hub récit — `/stories/pogofish/` for `?lang=fr`, `/en/stories/pogofish/` otherwise (`recitLinkFor`, `src/board/embed.ts`); inside the récit's iframe nothing renders, so the 640 px fit is unchanged.
- The frame is the story column wide (320–720 px) and 640 px tall; the layout must fit with no inner scroll.

### Prerendering

`npm run build` ends with `node scripts/prerender.mjs`, producing static
`dist/index.html` (English) and `dist/fr/index.html` (French) from the SPA.

**Prerender / build pipeline / `/fr` routing: load the `pogofish-prerendering`
skill** before touching `scripts/prerender.mjs`, `app/netlify.toml` build
settings, vite-plugin-pwa precache config, or French i18n routing. It explains
why hydration is deliberately disabled and the precache-manifest caveat.

## Committed artifacts

`wasm-pkg/` (built WASM package) and `app/public/models/` (ONNX models +
minimax table) are committed, not built in CI — regenerate and commit them
together. `archive/2026-04-phase5-snapshot/` is the pre-rewrite Python + TS
code, reference only: never import from it.

## Testing

- Rust workspace: `cargo test --workspace` (engine, search, train)
- Web app: `cd app && npx vitest run` (the board entry's tests are `src/board/embed.test.ts` and `src/ai/assets.test.ts`)
- Figures package: `cd figures && npm test && npm run build && ./scripts/check-dist.sh && npm run budget` (unit tests of the engine wrapper, the kit and every element; then the built package: the worker and the wasm stay separate files, never inlined, and the caps of `budget.json`); `.github/workflows/figures.yml` runs all four with the Rust engine tests on every push or PR touching `figures/`, `wasm-pkg/`, `crates/` or the experiment sources the data files are packed from
- Property tests: engine invariants via proptest (piece conservation, no stalemate, legal moves apply)

## Build Warning Exceptions

- `DeprecationWarning: You are using the legacy TorchScript-based ONNX export` — emitted by PyTorch 2.9+ in `tools/export_onnx.py`. Using the legacy path intentionally until `onnxscript` is added.
- `(!) Some chunks are larger than 500 kB after minification` — emitted by `vite build` for the main `index-*.js` chunk (≈637 kB raw, **214 kB gzipped**). Accepted rather than split: the article is prerendered, so JS never gates first paint, and the two heavy interactive scenes (`PlayScene`, `GlossaryConstellation`) already lazy-load as their own chunks. Splitting the remaining bundle would trade a measurable improvement for none. Do not silence it with `build.chunkSizeWarningLimit` — that would also hide a real regression. Revisit if the gzipped figure passes ~250 kB.

## Deployment

Netlify — static deploy of the `app/` build output. No server-side code. Base
directory must be `app` (that is where `netlify.toml` lives). See the
`pogofish-prerendering` skill for build-config detail.

`pogofish.revah.paris` is **retired** (2026-09-30): the hub redirects it to the
Pogofish récit, `https://william.revah.paris/stories/pogofish/` (French) and
`https://william.revah.paris/en/stories/pogofish/`. The récit now embeds the figures build
(its `<pogo-board>` plays the same round-2 net) from the hub's `public/pogo/`, not `app/dist-board/`; this repo no longer has a live
deployment of its own. `app/` is kept because `tools/article-visuals/figures-export.mjs`
and the figures real-browser check take `playwright-core` and Chromium from `app/node_modules`.

## Project-Specific Rules

- State space, measured (round 3, `docs/experiments/v3-solve.md`): 232,792,560 positions (board and player to move), 230,015,628 of them reachable from the start. Runtime and memory figures must be measured, or extrapolated from a measurement (a pilot) and labelled as such, never reasoned from nothing (plan rule 1).
- Round 2 trains on **`lc1-2`** (2026-09-27, `docs/experiments/v2-ruleset.md`): a position's third occurrence loses for the player who caused it. It started on the uncapped game; the pre-registered switch rule (more than 5 % of self-play games truncated, three iterations in a row) fired, so the owner switched (`docs/experiments/v2-az-uncapped.md`). Train with `--rules lc1-2 --features mover-relative-repetition`; the 1,000-ply safety limit stays (truncation is never a draw) and `train` stops by itself if the switch rule fires again. The round-1 variants remain in the engine: LC1 (repetition loss), LC2 (hard move cap: the player to move at the cap loses), LC3 (soft cap with draws).
- Training artifacts go in `models/` (gitignored). 8 GB RAM M2 Mac — keep neural nets small.
- The WASM shim at `app/src/engine/` translates between Rust serde format (snake_case, "White"/"Red") and old TS format (camelCase, "W"/"R"). Do not modify the Rust serialization to match TS — the shim handles it.
- Checkpoint loading is strict (`crates/train/src/checkpoint.rs`): a missing, unexpected or reshaped tensor is an error. Never load weights by copying only the names that match; that is how round 1 evaluated a "DQN" with random heads.
- tch-rs uses `|` as path separator in saved .pt files. The Python export script remaps to `.` when loading.
- **Deliberate identity, not the portfolio default:** ink `#121010` on a warm paper ground, a vermilion accent `#d94f2c`, Instrument Serif for display, Newsreader for body and JetBrains Mono for figures (`app/src/index.css` `@theme`). It meets three items of the global avoid-list (cream ground, clay-red accent, mono labels) on purpose — the owner chose to keep it (2026-09-25). Do not "fix" it toward the defaults.
