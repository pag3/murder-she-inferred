# Roadmap

## Direction

The pipeline works end to end: it chunks transcripts, runs inference that never
sees ahead of the current chunk, tracks suspects, and renders HTML outputs. The
next stage rests on two goals that support each other:

1. **A public benchmark for reasoning that has to work without seeing ahead.**

   > Can a model name the killer before Jessica reveals it — and is it
   > reasoning, or remembering?

   The key point is that every episode already names its culprit at the
   reveal. Scoring a model against the real culprit at every chunk gives a
   real evaluation without any hand-labelled episodes. Work that was parked
   for lack of labels (the old C2 and G1) is no longer blocked for this kind
   of scoring.

2. **Visualizations of how the model reasons.** The project has always been
   about *seeing* reasoning unfold over time. Make what the model believes,
   and why it changes its mind, visible and explorable: which lines of
   dialogue moved its suspicion, where it was confident and wrong, how
   different models and strategies split apart, and what happens when a
   clue is removed. The scores say *whether* a model reasoned well; the
   visualizations show *how* (Theme K).

Every scoring feature should come with a visualization, and every
visualization should be backed by data from a recorded run.

Categorized to-do list. Each theme is lettered, items numbered. Completed items
are kept for history.

## Phased Plan

Each phase builds on the one before it. Item IDs refer to the themes below.

1. **Foundations.** Structured outputs (B7), record/replay (F6), run provenance
   (E4), and a typed timeline schema (E3). After this, every run is
   reproducible and can be scored again later.
2. **Scoring and seeing.** Suspect probabilities (B8), the culprit reveal as
   ground truth (H1, H2), and scoring metrics (H3, H4), shipped together with
   the first visualizations of the model's reasoning: linking each change in
   belief to the evidence behind it (K1), and a picture of how certain the
   model is (K2).
3. **Rigor.** Running many models (H5), a test for whether models memorized
   the episodes (I1), comparing reasoning strategies (I2), and a human
   baseline (I3). Each comes with a view comparing them (K3–K5).
4. **Public showcase.** A static site with a leaderboard, interactive
   episode explorers, and episode stories (J1–J4).

## A — Local Workflow and Tooling

- [x] A1: Establish local data directory configuration
- [x] A2: Stabilize the documented local workflow (user manual, CONTRIBUTING, README, CLI)
- [x] A3: Set up GitHub Actions CI (pytest on push/PR, Python 3.10 + 3.13)
- [x] A5: Add Ruff for linting and formatting
- [ ] A4: Decide on dependency management (editable install vs PYTHONPATH)
- [ ] A6: Adopt an eval framework (e.g. Inspect) for running experiments, scoring them, and keeping their logs, rather than hand-rolled scripts

## B — Inference Quality

- [x] B1: Implement Codex CLI timeline inference with cumulative context
- [x] B2: Add scene-mode, paragraph-mode, line-mode, and fixed-size chunking with runt merging
- [x] B3: Add sliding window for transcript context (--context-window)
- [x] B4: Add per-suspect suspicion scores (0-100) to inference output
- [ ] B5: Define what counts as a strong elimination (reviewed transcript examples)
- [ ] B6: Add comparison workflows for alternate analyzers / prompts (enabled by record/replay F6 + provenance E4)
- [ ] B7: Use structured outputs (JSON-schema-constrained responses) on every backend that supports them, keeping tolerant parsing only as a fallback
- [ ] B8: Replace independent 0-100 scores with a probability distribution over suspects that sums to 1, plus an "unknown / not yet introduced" share
- [ ] B9: Use prompt caching for the context that grows with each chunk, to cut the cost and time of long episodes

## C — Evaluation and QC

- [x] C1: Add QC script with error rate, empty event, and state consistency checks
- [ ] C2: (Deferred — needs manually-validated episodes; none available yet) Define a repeatable QC workflow with reviewed gold-standard episodes
- [ ] C3: Build a comparison process for evaluating prompt or model changes (enabled by record/replay F6 + provenance E4; scored by Theme H)
- [ ] C4: Add interim, ground-truth-free curation signals (reveal cleanliness, suspect thrashing, suspicion dynamism) to help select compelling episodes to share

## D — Visualization and Outputs

- [x] D1: State-based heatmap timeline
- [x] D2: Evidence impact ladder
- [x] D3: Elimination bracket / survival board
- [x] D4: Suspicion race chart (line chart of scores over chunks)
- [x] D5: Reveal / climax treatment on heatmap and evidence ladder
- [x] D6: Index page linking all episode views
- [ ] D7: Ranked top-suspect cards (leaderboard snapshots at key moments)
- [ ] D8: Improve output visualization quality and shareability
- [ ] D9: Decide on output formats beyond HTML (PNG, SVG, etc.)
- [ ] D10: Chart the model's confidence in the real culprit over the episode, comparing models across many episodes (the project's headline chart)

## E — Data Contracts

- [x] E1: Build transcript chunking pipeline
- [x] E2: Implement initial timeline inference
- [ ] E3: Document the timeline JSON schema formally, as typed models (e.g. Pydantic) that also produce the JSON schema B7 uses
- [ ] E4: Embed run provenance (model, backend, prompt version/hash, params, timestamp) into timeline JSON and surface it on the HTML
- [ ] E5: Define the format for future manually-validated episode labels (per-chunk suspect states + final verdict), mirroring the timeline JSON — a forward-looking contract with no instances yet (see G1)
- [ ] E6: Define a small per-episode verdict file (culprit or culprits, chunk where the reveal happens, victim) — the ground truth for Theme H

## F — Local Model Inference

Add a local-model backend as an alternative to Codex CLI. Codex CLI remains
the primary path (uses chat subscription, no API credits). The local backend
targets any OpenAI-compatible server (Ollama, llama.cpp, LM Studio, OpenVINO)
so the same code works across Mac (Metal GPU) and Windows (CUDA, and eventually
NPU via OpenVINO/Vulkan).

- [x] F1: Refactor inference to separate prompt/parsing logic from the Codex CLI transport
- [x] F2: Add local-model backend that calls an OpenAI-compatible chat completions endpoint
- [x] F3: Add --backend flag (codex-cli | local) and --api-url / --model config
- [x] F4: Document recommended local setups per platform (Mac/Ollama, Windows/CUDA, Windows/NPU)
- [x] F5: Add unit/integration tests for the Codex CLI and local HTTP backends
- [ ] F6: Add record/replay backend — capture live LLM responses during inference and replay them offline for deterministic re-rendering, cheap visualization iteration, and reproducible shareable artifacts
- [ ] F7: Add hosted frontier-model backends (e.g. Anthropic, OpenAI, Google), including reasoning / extended-thinking settings, so they can be compared in H5

## G — Future Training Work

Gated on a manually-validated dataset of suspect progression that does not exist
yet and cannot be sourced today. Parked until such labels become available. The
record/replay (F6) and provenance (E4) work is the substrate that will let past
runs be scored retroactively once labels exist. Scoring against the episode's
real culprit (Theme H) does not need these labels.

- [ ] G1: Define labeling format, dataset expectations, and evaluation approach (see E5)

## H — Benchmark and Scoring

Score each run against the culprit named at the episode's reveal.

- [ ] H1: Extract the culprit from the reveal (LLM-assisted, with a human check) into the verdict files from E6
- [ ] H2: Exclude the reveal and everything after it from scoring, so models are only credited for calling it before the show does
- [ ] H3: Score each chunk's probabilities against the real culprit (Brier score, log-loss) and summarize per episode
- [ ] H4: Add story-level metrics: *time-to-solve* (the point after which the model stays on the right culprit), *beat-the-reveal* rate, and *red-herring susceptibility* (how much probability went to suspects later shown innocent)
- [ ] H5: Run the same episodes across many models (frontier, reasoning, local) and generate a leaderboard

## I — Rigor and Research Questions

- [ ] I1: Test for memorization: replace character names with consistent new ones (and optionally hide the episode title) and measure how much accuracy drops compared with the original transcript
- [ ] I2: Compare reasoning strategies: one call per chunk with the growing context, reasoning models, an agent that keeps a running case file, and a single long-context pass that is only allowed to read up to each point
- [ ] I3: Human baseline: a lightweight play-along page where people make chunk-by-chunk guesses, scored on the same metrics
- [ ] I4: Update docs/spec.md to bring probabilities and scoring into scope (the spec currently lists accurate probability modeling as out of scope)

## J — Public Showcase

Transcripts stay out of the repo and the site (copyrighted). Publish only
derived outputs and short quotes.

- [ ] J1: Static site (GitHub Pages) built from the run outputs
- [ ] J2: Leaderboard page built from H5, linking each entry to the run that produced it (E4)
- [ ] J3: Scroll-driven story for each episode, built from the existing heatmap, ladder, bracket, and race views
- [ ] J4: Write-up of findings (models vs. Jessica, memorization results, which reasoning strategies worked best)
- [ ] J5: Interactive episode explorer: scrub through the episode and see, at each point, the transcript, the model's beliefs, its reasoning, and the evidence behind each change, all kept in sync

## K — Visualizing How the Model Reasons

Make the model's reasoning inspectable, not just its conclusions. Every view
is built from recorded runs (F6) so it can be re-rendered without calling the
model again.

- [ ] K1: Link each change in belief to its evidence: have the model cite the transcript lines behind each probability shift, then highlight those lines in the transcript, connected to the change they caused
- [ ] K2: Picture of certainty over time: how spread out the model's beliefs are at each point (entropy), the moments it commits, and where it is confidently wrong
- [ ] K3: Model disagreement map: where different models or strategies agree, split apart, or come back together over the same episode
- [ ] K4: Reasoning-trace view: show the model's reasoning, or the summary that reasoning models expose, for each chunk next to its belief update, and for the case-file agent (I2) show how the file grows and gets revised
- [ ] K5: Remove-a-clue experiments: take out or change a single clue, re-run from that point, and show how the belief curve changes, revealing which clues the model actually relies on
- [ ] K6: Before-and-after renaming view for I1: the same episode run with real and swapped names, side by side, so memorization is visible rather than just a number
- [ ] K7: Visual style guide for all views (palette, typography, the visual language for suspect states and the reveal) so every output looks like it belongs to one project
