# FHE Application Design: an AI Agent Skill for FHE

An AI Agent Skill that guides developers through designing and building Fully Homomorphic Encryption (FHE) applications with OpenFHE. It provides a twelve-stage methodology (Stages 0–11) covering the full design process, from build environment and privacy model through implementation, protocol specification, a Niobium Fog deployment, and optimization of the running application.

## What This Skill Does

When a user asks the agent to design an FHE application, this skill provides structured guidance through twelve stages (0–11), beginning with a one-time environment setup:

0. **Prepare the environment** — build the FHE-dev container from the skill's Dockerfile (Niobium's instrumented OpenFHE + `libnbfhetch`, plus the Python twin stack: numpy, and CPU torch for a PyTorch reference); run a smoke test so the twin and the FHE program can both be built and run before design starts
1. **Privacy model** — identify parties, adversaries, encryption model (single vs. independent encryptors), output privacy, and output integrity (transciphering)
2. **Feasibility assessment** — data-obliviousness, arithmetic lane, multiplicative depth, SIMD parallelism
3. **Plaintext algorithm** — get it working unencrypted first, with client-server separation
4. **Scheme selection** — CKKS vs. BFV vs. BGV, with justification
5. **Circuit design** — SIMD packing, comparison strategies, depth budget, transciphering layer
6. **Parameter selection** — ring dimension, depth, scaling modulus, size/bandwidth estimation
7. **Build and validate the faithful twin** — complete the FHE-shaped plaintext twin at the chosen parameters, run it on the test data, compare to the reference, and gate on the result (approval in interactive runs; proceed + record in autonomous runs)
8. **Implement the FHE program** — OpenFHE C++ four-program architecture (keygen, encrypt, server, decrypt, plus a test runner) and a separate-process demo
9. **Protocol specification** — message flow, threat model, information leakage, integrity guarantees
10. **Fog deployment** — run the app in its default (Fog) mode to generate the FHETCH trace, validate it through the local simulator against the twin, and optionally submit it to the Niobium Fog
11. **Optimization** — only once the application runs: measure the boundary sizes and timings, then apply one optimization at a time behind a switch and re-validate to the same bar — seed-expanded evaluation keys, level-matched or fully depleted inputs bootstrapped on arrival, hybrid FHE (symmetric input transciphering), result compression, a smaller rotation key set traded for extra rotations — recording each trade in an optimization ledger

The skill ensures that common protocol-level errors are caught early: packing data across privacy boundaries, ignoring output integrity when the decryptor differs from the consumer, conflating SIMD parallelism with task-level concurrency, and over-provisioning ciphertext depth.

## Prerequisites

The skill assumes the user:

- Is comfortable writing C++ or Python
- Has a basic understanding of what encryption does (not necessarily FHE-specific knowledge)
- Has access to OpenFHE (the skill references OpenFHE APIs throughout)

The skill does *not* assume prior FHE experience. It is designed to take a developer from "I have a computation I want to run on encrypted data" to a working implementation.

Run it in a coding agent inside an IDE or terminal (for example Claude Code in VS Code), not in a browser chat. The build stages change, build and run the code many times, and only an agent working in your project folder can do that loop itself. In a browser chat every change becomes a file to download, extract, place and run by hand. Someone who doesn't use a terminal can still follow the skill in VS Code with the Claude Code extension, because the agent runs the commands. Setup steps: [Where to run the skill](references/environment-setup.md#where-to-run-the-skill-an-ide-not-a-browser-chat).

## Installation

This skill ships in the [`niobium-skills`](https://github.com/NiobiumInc/niobium-skills)
catalog as an [Agent Skill](https://agentskills.io/specification) — a portable `SKILL.md`
plus `references/`. It works with any agent that supports the standard.

### Claude Cowork (plugin UI — not the CLI below)

Cowork installs skills as **plugins** through its own interface. Do **not** use the
`npx`/`gh` CLIs in the next sections for Cowork — those write to a coding agent's
`.claude/skills/` (hence the "Claude Code" target and a `--global` option that doesn't
apply to Cowork). Instead, add this catalog as a plugin marketplace:

1. Open the **Cowork** tab, then **Customize** in the left sidebar → **Plugins**.
2. Under **Personal plugins**, click **+** → **Add marketplace** → **Add from a
   repository**, and enter `https://github.com/NiobiumInc/niobium-skills`.
3. Click **Browse plugins**, find **fhe-application-design**, and click **Install**.
4. In a task, type `/` (or the **+** button) to invoke the **Azimuth** skill.

Stage 0's build-and-run environment (the FHE-dev container) is a separate setup step — the skill walks you through it.

### Coding agents: universal installer

```bash
npx skills add NiobiumInc/niobium-skills --skill fhe-application-design
```

This uses [skills.sh](https://skills.sh), a third-party cross-agent installer. It
auto-detects your agent and writes the full skill folder (including `references/`) to the
right directory — supporting Claude Code, Cursor, Codex, GitHub Copilot, Windsurf, Gemini,
Cline, and ~20 more. (For **Cowork**, use the plugin UI above instead.)

### GitHub CLI

```bash
gh skill install NiobiumInc/niobium-skills fhe-application-design
```

### Fallback: manual install

Clone the catalog and copy this skill's folder (preserving `references/`) into the location
for your agent:

```bash
git clone https://github.com/NiobiumInc/niobium-skills
cp -r niobium-skills/skills/fhe-application-design ~/.claude/skills/fhe-application-design
```

| Agent | Per-project | Per-user |
| --- | --- | --- |
| Claude family | `.claude/skills/fhe-application-design/` | `~/.claude/skills/fhe-application-design/` |
| Codex CLI | `.agents/skills/fhe-application-design/` | `~/.agents/skills/fhe-application-design/` |
| Other agentskills.io agents (Cursor, Copilot, Windsurf, Gemini, Cline) | `.agents/skills/fhe-application-design/` | `~/.agents/skills/fhe-application-design/` |

Notes:

- The installed directory name must match the `name` in `SKILL.md` frontmatter (`fhe-application-design`).
- Preserve the folder structure — `SKILL.md` references files in `references/` by relative path.
- Your agent may need a restart to detect the newly installed skill.
- Codex scans `.agents/skills` from the current working directory up to the repo root.
- For any agent not listed here, use the `npx skills add` installer above or see
  [agentskills.io](https://agentskills.io) — don't assume an install path.

## Directory Structure

Within the `niobium-skills` catalog, this skill is self-contained at
`skills/fhe-application-design/`:

```
skills/fhe-application-design/
├── SKILL.md                  # Main skill instructions (read by the agent)
├── README.md                 # This file (for human readers)
├── LICENSE                   # Apache-2.0 (bundled so an installed skill is self-contained)
├── environment/              # Stage 0 build-and-run environment
│   ├── Dockerfile            # Builds the FHE-dev container (instrumented OpenFHE + libnbfhetch)
│   ├── boot_lab.cpp          # fhe-boot-lab: measures real CKKS bootstrap accuracy (Stage 6)
│   ├── seedkey_lab.cpp       # fhe-seedkey-lab: proves application-owned seeded keys (Stage 11)
│   └── cheb_lab.cpp          # fhe-cheb-lab: approximation bias vs. CKKS evaluation noise (Stages 3-7)
├── scripts/
│   └── cheb_fit.py           # fits and compares polynomial approximations on measured operands
├── references/               # Domain knowledge files read on demand
│   ├── environment-setup.md
│   ├── explaining-fhe-to-newcomers.md
│   ├── fhe-privacy-model.md
│   ├── fhe-what-fhe-can-and-cannot-do.md
│   ├── fhe-scheme-selection.md
│   ├── building-your-first-fhe-application.md
│   ├── fhe-application-dialogue.md
│   ├── example-set-membership.md
│   ├── example-fetch-by-similarity.md
│   ├── example-network-intrusion-detection.md
│   ├── openfhe-examples-catalog.md
│   ├── run-harness.md
│   ├── implementing-with-openfhe.md
│   ├── implementing-with-nb-dsl.md
│   ├── niobium-client-fog-variant.md
│   ├── debugging-the-encrypted-run.md
│   ├── deep-models-under-fhe.md
│   ├── performance-and-packing.md
│   ├── optimizing-the-running-application.md
│   └── approximating-nonlinear-functions.md
└── evals/                    # Evaluation suite for skill quality
    └── evals.json
```

The `references/` directory contains ~2,650 lines of domain knowledge that the agent reads selectively during each stage. These include an FHE-for-newcomers explainer, worked examples (set membership search, similarity fetch, network intrusion detection), scheme selection guidance, an OpenFHE API catalog, the OpenFHE implementation guide with its run harness, and the Niobium Fog deployment reference.

The `evals/` directory contains ten scenarios for regression testing, described under Maintainer Notes. These are development artifacts — not needed by end users, but useful for anyone modifying SKILL.md.

## Version History

**v0.17.0 (current)** — Stage 8 builds new applications with OpenFHE by default and no longer asks which implementation path to use. The `nb` DSL is deprecated: the skill continues to work in it for applications already written in it and for users who ask for it by name or through a saved preference, tells those users about the deprecation once, and keeps all DSL-specific guidance in `references/implementing-with-nb-dsl.md`. The eval suite grows to nine scenarios with an existing-DSL-project case. The skill's informal name is now **Azimuth** (formerly FHEanna); the attribution notice every generated file carries reads `Generated by the Niobium FHE Application Design AI Assistant (Azimuth).`, and the install and trigger name `fhe-application-design` is unchanged.

**v0.16.1** — Tool fixes found by running the labs from the published v0.16.0 image. `fhe-cheb-lab` now accepts the documented `coeffs:FILE:func` form (it aborted on it), reports the coefficient 1-norm with `c₀/2` as `cheb_fit.py` does, and charges levels from the measured Paterson–Stockmeyer table; `cheb_fit.py` gains `--coeffs OUT.txt`, the one-per-line file the lab and a C++ server read, so the fit tool and the lab connect without a hand conversion. The reference's coefficient-norm table is refreshed to the corrected convention.

**v0.16.0** — Approximation error gets its own method. A new `references/approximating-nonlinear-functions.md` separates the three errors a polynomial stand-in produces (approximation bias, CKKS evaluation noise, downstream amplification), compares fitting methods (OpenFHE's Chebyshev interpolation, least squares, data-weighted least squares, discrete minimax) and when each wins, covers composite polynomials for sign/ReLU/comparison, Newton iteration for reciprocals and inverse square roots, symmetry, the coefficient-norm noise rule, and polynomial-aware calibration and fine-tuning. Two tools back it: `scripts/cheb_fit.py` fits and compares methods on the measured operand distribution and emits coefficients in OpenFHE's convention for both the circuit and the twin, and `fhe-cheb-lab` in the image evaluates a series under CKKS and reports bias and noise as two numbers with a scaling sweep. A seventh eval scenario exercises the method.

**v0.15.0** — Adds Stage 11, optimizing the running application: a post-deployment pass that starts from the measured boundary sizes and timings, applies one optimization at a time behind a switch, and re-validates each to the Stage 7 bar. The new `references/optimizing-the-running-application.md` covers the sizing model and the catalogue — seed-expanded evaluation keys, hierarchical and level-trimmed rotation keys, level-matched and fully depleted inputs (bootstrapped on arrival), secret-key encryption, hybrid FHE (symmetric input transciphering with Rubato/HERA), result compression, bit-packed serialization and transport — each with its savings, costs, prerequisites, library-support status, and re-validation steps, plus the optimization ledger for the results report. The FHE-dev image gains a second probe, `fhe-seedkey-lab`, which proves application-owned seeded key generation (half-size public, relinearization and rotation keys) re-expands bit-identically and computes at the library's noise floor for the installed OpenFHE build. The eval suite grows to six scenarios with a per-request traffic-reduction case.

**v0.14.0** — Stage 0 gains a second way to provision the build-and-run environment: a local niobium-client source build on the host, alongside the FHE-dev image. One mode-aware run harness (keyed on `NIOBIUM_CLIENT_DIR`) drives both, so the build and run commands are identical whether the SDK comes from the image or a local checkout. The FHE-dev image is published for both `linux/amd64` and `linux/arm64`, so Apple Silicon hosts run it natively.

**v0.13.0** — Extends the methodology to eleven stages (Stages 0–10), carrying a design through implementation to a Niobium Fog deployment. The eval suite is now five scenarios (`evals/evals.json`), each pairing a prompt with an `expected_output` narrative.

Changes across iterations:

- **Iteration 1:** Initial 8-stage methodology with scheme selection, circuit design, parameter selection, and implementation guidance.
- **Iteration 2:** Added Stage 1 Question 2 (single vs. independent encryptors) and Stage 5 packing-privacy cross-check. Fixes a flaw where the skill recommended column-major SIMD packing without verifying the encryption model supports it.
- **Iteration 3:** Added output integrity via transciphering (Stage 1 Question 5, Stage 5 transciphering section, Stage 8 protocol item). Addresses the protocol flaw where a decryptor can misrepresent results to the consumer.
- **Iteration 4:** Refined to dual-output transciphering pattern (decryptor sees result AND passes opaque symmetric ciphertext to consumer). Added honest SIMD assessment distinguishing task-level concurrency from SIMD parallelism. Added ciphertext/key size estimation formulas to Stage 6. Restructured the implementation stage around four separate programs (keygen, encrypt, server, decrypt) plus a test runner.
- **Iteration 5:** Extended the flow to eleven stages (Stages 0–10). Stage 0 now builds the FHE-dev container from the skill's own `environment/Dockerfile` (Niobium's instrumented OpenFHE fork + `libnbfhetch`, compiled from source on first build) instead of pulling a prebuilt image. Stage 8 splits into parallel OpenFHE C++ and Niobium `nb` DSL implementation references over a shared run harness. Added Stage 10 (Fog deployment): run the app in its default Fog mode to generate an FHETCH trace, validate it through the local simulator against the twin, and optionally submit it to the Niobium Fog. Added an FHE-for-newcomers explainer and a standalone environment-setup reference, and grew the eval suite to five scenarios (adding two niobium-client implementation cases).
- **Iteration 6:** Added a second Stage 0 provisioning path (a local niobium-client source build on the host, alongside the FHE-dev image), selected by `NIOBIUM_CLIENT_DIR`, with one generated `run-in-container.sh` that runs commands on the host or in the image behind a single interface. Made the run harness path-aware for both the OpenFHE and `nb` DSL implementations (per-path build commands, the DSL stage-binary interface, a batched-vs-per-record `run_test` variant), let an app vendor the client as a committed submodule or reuse a shared checkout, and published the FHE-dev image for `linux/amd64` and `linux/arm64` so Apple Silicon hosts run it natively. Hardened the flow through a test-driven loop of clean-room builds: the local build installs `NiobiumFhetchConfig.cmake` for `find_package`, the container wrapper forwards run knobs and is safe under bash 3.2, `--sim-full` gets its own run directory, peak RSS is read via `getrusage`, and the DSL path documents its `nbc` module invocation, local-replay routing, and codegen pitfalls.
- **Iteration 7:** Added Stage 11 (optimizing the running application) and its reference, extending the flow to twelve stages (Stages 0–11). Optimizations are gated on a passing Stage 10 run, chosen from the measured ledger rather than from a list of techniques, applied one at a time behind a switch, and re-validated to the Stage 7 tolerance; the reference catalogues key-material, upload, download, transport, and compute-side optimizations with their trades and library-support status.

## Maintainer Notes

If you modify SKILL.md, re-run the eval suite (`evals/evals.json`) to check for regressions. It holds ten scenarios, each pairing a prompt with an `expected_output` that describes the design decisions a correct walkthrough must reach:

- **Credit scoring** (independent encryptors, output integrity problem, logistic regression circuit) — exercises transciphering, packing-privacy consistency, SIMD honesty
- **Credential search** (single encryptor for database, no integrity problem, set membership) — exercises column-major packing, scale handling, comparison circuit design
- **Salary statistics** (multi-party, threshold/shared key considerations, aggregation) — exercises multi-party awareness, packing-privacy with shared keys, low-depth circuit
- **Fraud-flag checker** (niobium-client repo, single encryptor, server data stays plaintext, CKKS nearest-match) — exercises end-to-end implementation and a squared-distance/iterated-squaring circuit
- **Encrypted voting tally** (a new application requested in the `nb` DSL, independent encryptors) — exercises the one-time deprecation notice with the DSL request honored, the exact-integer tradeoff between a CKKS DSL build with rounding and a BFV build in OpenFHE, and the per-voter packing constraint
- **Sigmoid operand range vs. degree budget** (a trained MLP whose sigmoid operands span far beyond their p99.9 band, with a depth budget that caps the degree at 27) — exercises the approximation method: measuring operands, data-weighted or minimax fits at the same degree, separating bias from noise with the lab, recalibrating the decision threshold, and refusing to buy accuracy with depth
- **Rotation key set for a BSGS classifier** (a passing CKKS image classifier whose rotation keys dominate the upload) — exercises Stage 11 A6: trading a smaller rotation key set for extra rotations, costed from the measured ledger
- **Existing DSL project** (an application already written in `.niob`, asked for a small-ring local test profile) — exercises detecting the DSL project, giving the deprecation notice once, and continuing the work in the DSL per its reference
- **Browser chat, non-developer** (someone in claude.ai with no terminal asking for an app to be built) — exercises the run-location check: recognizing the browser, recommending an IDE with Claude Code before Stage 0 or hand-off mode, and offering to do the design stages in the browser first
- **Per-request traffic reduction** (a passing, deployed CKKS app whose 200 MB upload is the complaint) — exercises Stage 11: gating on a working application, starting from the measured ledger, ordering the candidates honestly (result compression is free, level-matching gains nothing in a tight design, depleted-input bootstrapping and hybrid FHE are costed as trades), one change at a time with re-validation to the Stage 7 tolerance, and presenting the trades in the user's terms

The three design scenarios (credit scoring, credential search, salary statistics) target the protocol-level checks that distinguish the skill from an unguided baseline — output integrity, packing-privacy consistency, and honest SIMD assessment — which are real flaws that would produce insecure or broken deployments. The fraud-flag scenario exercises the OpenFHE implementation path, and with the voting-tally and existing-DSL-project scenarios it covers the DSL handling introduced in v0.17.0. The traffic-reduction scenario exercises the Stage 11 optimization pass added in v0.15.0.
