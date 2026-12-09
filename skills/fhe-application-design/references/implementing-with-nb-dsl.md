# Working on an `nb` DSL Application

The `nb` DSL is deprecated. This reference serves two cases: an application that is
already written in the DSL, recognizable by `.niob` sources or a generated `nb_out/`
directory in the application's own directory, and an application the user asked to
have written in the DSL. Other new applications are built with OpenFHE per
`implementing-with-openfhe.md`. SKILL.md Stage 8 ("Applications in the `nb` DSL")
says how to recognize each case and what to tell the user. Everything DSL-specific the
skill knows is in this file; the other references describe the OpenFHE build.

The `nb` domain-specific language and its `nbc` cross-compiler live in the
[niobium-client](https://github.com/NiobiumInc/niobium-client) repository under
`dsl_fhe/`. The DSL compiles `.niob` source to OpenFHE C++ and generates the parts
an OpenFHE application writes by hand: the four-program architecture, serialization,
CMake, key generation matched to the operations used, and Niobium record/replay
instrumentation. It covers the common CKKS designs this skill targets; the constructs
outside it are listed under *What still requires raw OpenFHE*.

Stage 8's contract in SKILL.md applies to a DSL application unchanged: the same
deliverables (`run_test` and the run harness, the client/server two-process demo,
client-side input-bounds enforcement, twin validation, and Fog deployment) are
required. The [deliverable contract in DSL form](#the-stage-8-deliverable-contract-in-dsl-form)
below maps each one to its DSL realization. A new DSL application gets all of them. For an application that already exists,
re-run `run_test` after a change and report its result as measured, and keep the
deliverables the application already has in working order. If one from the list is
missing there, tell the user and leave adding it to their decision.

Authoritative language docs (read as needed; paths relative to `dsl_fhe/`):

| File | Content |
|---|---|
| `NB_LANGUAGE.md` | Language reference — types, syntax, built-in functions |
| `GRAMMAR.md` | Formal EBNF grammar |
| `HOWTO.md` | Step-by-step guide for adding a new example (Makefile targets, testing) |
| `CLAUDE.md` | Codegen internals and known pitfalls |

## How design outputs map to DSL constructs

Every artifact Stages 1–6 produce has a direct DSL counterpart. Use this table
to transcribe the design:

| Design output (stage) | DSL construct |
|---|---|
| Parties and trust boundaries (1) | `@client` / `@server` function annotations — compiled to separate binaries; server code referencing `SecretKey` or calling `decrypt()` is a **compile error** |
| What crosses the wire (1, 8) | `wire` type declarations — the compiler generates all serialization; a stage's `reads(...)`/`writes(...)` clauses are a machine-checked message-flow spec |
| Who encrypts / packing legality (1, 5) | Expressed in *which stage does the encrypting*, and **compiler-checked**: annotate independent-encryptor stages `@encryptors(independent)` and `encrypt()` of a column slice spanning records is a compile error (cross-owner SIMD packing). Single encryptor (default) → one `@client` stage packs records across slots, column-major |
| Scheme selection (4) | `scheme CKKS { ... }` block. **The DSL is CKKS-only today** — a BFV/BGV design must use raw OpenFHE |
| Depth budget (5, 6) | `depth:` in the scheme block; per-instance via `scheme.override(depth: inst.depth)`. The compiler **errors** when the statically tracked multiplication chain exceeds the budget (a sound lower bound) and warns on heavy over-provisioning. `chebyshev` with a literal/const `degree:` is a **modeled subcircuit**: it charges `ceil(log2(degree+1)) + 1` levels into the tracker (59 → 7, 119 → 8, …); non-literal degrees stay depth-opaque |
| Security ↔ parameters frontier (6) | Compile-time advisor: `nbc check` emits a `note:` computing `logQ ≈ first_mod + depth × q_i` and the minimum ring dimension for the declared security level (HE-standard tables), flagging declared `ring_dim`s below target (warning if no `scheme.override(security:)` dev profile covers them). Use it to trade q_i / depth / approximation degree against N |
| Ring dimension / slots (6) | A literal `ring_dim` in the `scheme` block for a single fixed ring, or a `ring_dim` field on the `Instance` struct for a per-profile ring (applied automatically). Set it in one of those two places, or codegen infers it from the slot count. `scheme.override(ring_dim:)` is a no-op. `n_slots = ring_dim / 2` for CKKS |
| Security level (6) | `security:` in the scheme block; `scheme.override(security: not_set)` for toy/dev profiles |
| Scaling / first modulus (6) | `precision:` (scaling mod size) and `first_mod:` in the scheme block |
| Rotation keys (6) | `requires { add, mul, rotate, ... }` — keygen is generated to match; `slot_sum` uses EvalSum keys which are always generated |
| Column-major packing (5) | Load a row-major matrix with `load_matrix<f64>(path, cols)`, slice columns with `m[a..b, col]`, and `encrypt(pk, column)` — one ciphertext per feature/position |
| Comparison circuits (5) | Squared distance + iterated squaring: `diff * diff` accumulation + a squaring loop. Chebyshev: `chebyshev(|x| f(x), ct, domain: [lo, hi], degree: d)` |
| Slot aggregation (5) | `ct \|> slot_sum(n_slots)` (EvalSum, no depth cost) |
| Deferred relinearization (5) | `a *_norelin b` accumulation followed by `relin(acc)` |
| Four-program architecture (7) | One `@stage("name")` function per program — keygen / encrypt / server-compute / decrypt each becomes a standalone binary with CLI parsing, serialization, and (for `@server @hardware` stages) record/replay instrumentation |
| run_test (7) | Run the generated stage binaries in order, verifying against the plaintext reference |
| Protocol spec + client/server demo (8, 9) | The domains, wire types, and `reads`/`writes` clauses document the message flow; you still write the threat-model prose and stand up the required two-process demo. See the deliverable contract below |

## The Stage 8 deliverable contract, in DSL form

Stage 8's deliverables are the ones SKILL.md defines. The DSL realizes each as
follows; a DSL application carries all of them.

- **Trust boundary and negative test.** The `@client` / `@server` split is the
  primary guarantee: a `@server` stage that references `SecretKey` or calls
  `decrypt()` is a compile error, so the server binary cannot touch the secret key
  by construction. Also ship the runtime guard the contract asks for: provision the
  server home with no `sk.bin`, and have `run_test` assert its absence before
  launching the server. (Keep both: the compile-time split is the stronger
  guarantee; the runtime guard is what a reviewer checks.)
- **Client-side input-bounds enforcement.** The DSL sees only fixed-length numeric
  vectors, so enforce the Stage-5 bounds decision (reject or winsorize) in the
  `harness/` before `encrypt()`, and commit the bounds file; an out-of-domain input
  must be clipped or rejected there, never silently encrypted.
- **`run_test` and the run harness.** Generate the same `run.sh`,
  `run_test.sh` (the four modes with the Fog as the default target), and `Makefile`
  described in `run-harness.md`. The pass criterion is unchanged: encrypted output
  against the harness's faithful twin (Stage 7, polynomial activations) within the
  recorded noise tolerance, zero decision flips. Build the generated `nb_out/`
  project (step 3 of the Workflow), run the stage binaries in order, and report the
  same metrics: the application's own quality first, then FHE-vs-twin error, then the
  deployment profile. Wire `fhetch_sim` (`NBCC_FHETCH_SIM`, `LD_LIBRARY_PATH`) into
  the `--sim` mode. Local replay is routed by **`NBCC_FHETCH_DRIVER`** (point it at
  `<niobium-client>/vendor/niobium-fhetch/build/tests/fhetch_driver/fhetch_driver`),
  plus `LD_LIBRARY_PATH` (and `DYLD_LIBRARY_PATH` on macOS) covering
  `vendor/lib/openfhe/lib` and the fhetch build. `run-harness.md` is written for a
  hand-written OpenFHE build; [The run harness on a DSL application](#the-run-harness-on-a-dsl-application)
  below gives what changes (the build command and the stage-binary interface).
- **Client/server two-process demo.** Required here too. The `@stage` binaries
  already run as separate processes exchanging serialized files; stand them up as
  the contract specifies: two homes, the secret key only client-side, only ciphertext
  crossing, byte-count logging, and a server home safe to copy to an untrusted host.
  The `@server` binary has **no runtime secret-key guard** (the compile-time
  `@server` / `SecretKey` ban is the real guarantee), so enforce key absence in the
  harness: `run_test` and the demo launcher assert there is no `sk.bin` in the server
  home before starting the server, rather than relying on the server to refuse one.
- **Fog deployment.** A `@server @hardware(cache_key: [...])` stage compiles with the
  Niobium record/replay instrumentation built in, so the default `run_test` dispatch
  under `fog submit --target=FOG` works the same as in a hand-written OpenFHE app, with no
  hand-written `niobium::compiler()` calls. The `--target` rules and the
  minimum-ring-dim guard in `niobium-client-fog-variant.md` apply unchanged.
  **Hollow recording is automatic:** the codegen recovers the `--hollow` flag via
  `is_hollow_mode()` after `init()`, brackets the record pass with
  `enable_hollow_mode()`, and rehydrates `vec<enc>` results from the replay. The Fog
  and `--sim` record hollow, `--sim-full` records real math with the ring-level
  ciphertext-identity check.

## The run harness on a DSL application

`run-harness.md` specifies the wrapper, `run_test.sh`, the `Makefile`, the
`.gitignore`, and the run README for a hand-written OpenFHE build. A DSL application
ships the same files with the differences in this section.

### `run_test.sh`

The `run_test.sh` skeleton in `run-harness.md` uses the hand-written OpenFHE binary interface
(`"$BUILD/<app>_keygen" "$CLIENT"`). Generated DSL binaries differ; keep the
skeleton's structure (the four modes, the two homes, the negative test, the
reporting order) and change:

- **Binary interface: a profile index plus the working directory, not a home
  argument.** Each generated `@stage("name")` binary takes the profile index as
  `argv[1]` and reads/writes relative to the current directory (`root()` is the
  process CWD). Provision each home and `cd` into it before running the stage:
  `(cd "$SERVER" && "$BUILD/<stage-name>" "$PROFILE")`, with `BUILD=nb_out/build`.
  The binaries are named for their `@stage`s (`key_generation`, `encrypt_...`, the
  server-compute stage, `decrypt_...`), not
  `<app>_keygen`/`_encrypt`/`_server`/`_decrypt`.
- **Sim modes need two server invocations; `--cpu` also records a trace.** The
  generated `@hardware` server replays only on a cache-valid run: a first `--sim` /
  `--sim-full` invocation records the trace and stops, serializing a placeholder, and
  only a second invocation calls `replay()` and reconstructs the real values. Clear
  the trace cache once at the top, then invoke the server **twice** for the sim modes
  (a single invocation decrypts garbage). `--cpu` computes real math in one pass but
  still records, so a `<stage>_workload_*` dir and a `.fhetch` file appear under
  `--cpu` too — cover them in `.gitignore` and the Makefile `clean`.
- **Negative test: assert key absence, don't expect the server to refuse.** The
  generated `@server` binary has no runtime secret-key guard (the compile-time
  `@server` / `SecretKey` split is the guarantee), so `run_test` asserts there is no
  `sk.bin` in the server home before launching, rather than planting one and
  expecting a nonzero exit.
- **Server key set and local-replay routing.** Provision `cc`/`pk`/`mk`/`rk` into
  the server home: the generated `@server` hard-requires `rk.bin`
  (EvalSum/automorphism keys) and aborts with "Failed to load EvalAutomorphism key"
  without it, even for a rotation-free circuit (pitfall 6 below). Local `--sim`/`--sim-full` replay is routed by
  `NBCC_FHETCH_DRIVER`
  (`$NIOBIUM_CLIENT_DIR/vendor/niobium-fhetch/build/tests/fhetch_driver/fhetch_driver`)
  plus `LD_LIBRARY_PATH` (and `DYLD_LIBRARY_PATH` on macOS).
- **Small-ring local testing.** The `@hardware` record path enforces the N = 2^16
  hardware floor and aborts a deliberately small local ring ("Ring dimension … not
  compatible with Niobium Hardware") unless `--no-ring-dim-check` is passed to the
  stage binary — forward `$RINGCHK` to the DSL server for local `--cpu`/`--sim` as
  the OpenFHE skeleton does. Set the small ring itself via a `ring_dim` field on the
  `Instance` struct (a literal `ring_dim` in the `scheme` block fixes it for all
  profiles; `scheme.override(ring_dim:)` is a no-op).

### Build command

Build the generated `nb_out/` project, which locates the SDK via
`NIOBIUM_CLIENT_ROOT` (it does not use `find_package` / `CMAKE_PREFIX_PATH`):

```bash
NC="${NIOBIUM_CLIENT_DIR:-/opt/niobium-client}"
./run.sh "cmake -S nb_out -B nb_out/build -DNIOBIUM_CLIENT_ROOT='$NC' \
    && cmake --build nb_out/build -j"
./run.sh "./run_test.sh --cpu"
```

In local mode `nbc` runs in place from the checkout in `NIOBIUM_CLIENT_DIR` and needs
no install (step 3 of the Workflow gives the invocation). In container mode it ships
in the image.

### `.gitignore`, `clean`, the README, and the attribution notice

- **`.gitignore` and `clean`.** The build tree is `nb_out/build/`. Keep the generated
  `nb_out/` sources and ignore only its build directory:

  ```gitignore
  # Build tree (keep the generated nb_out sources, ignore its build/)
  /nb_out/build/
  ```

  `make clean` removes `nb_out/build/` and the run artifacts. The `.niob` sources and
  the generated `nb_out/` survive a `clean`, alongside the committed inputs under
  `data/`.
- **The README notes what `nb_out/` is.** The committed `nb_out/` is a readable
  snapshot of the `nbc` output and is not pinned to a container version: the build
  regenerates it from the `.niob` sources with the image's `nbc`, so a change under
  `nb_out/` after a build is expected toolchain drift, and the `.niob` sources are the
  source of truth.
- **Attribution notice.** `.niob` files the skill writes carry the same first-line
  notice as the other generated code (SKILL.md, "Attribution notice on every
  generated artifact").

## Workflow

1. **Plaintext preprocessing stays outside the DSL.** Anything string-shaped or
   data-wrangling (name encoding, Soundex, dataset generation, padding,
   computing the expected reference output) belongs in a small Python harness
   (a `harness/` directory in your project). The DSL sees only fixed-length
   numeric matrices/vectors, loaded with `load_matrix`/`load_vec`. The harness
   should also print/compute the **expected plaintext result** so the decrypt
   stage can verify against it — this is the Stage 3 "ground truth" discipline.
   The compiler reinforces it: for every stage free of non-twinnable
   constructs (`extern_call`, `replicate`, `running_sums`, `load_model`), it
   ALSO generates a `<stage>_ref` **cleartext reference twin** — the same
   `.niob` circuit with plaintext semantics (`enc<T>` → slot vectors, FHE ops →
   elementwise arithmetic, `chebyshev` → the true function). Run the `_ref`
   pipeline in the clear to measure the approximation cost, the gap between the
   polynomial circuit and the true nonlinearities, at design time. Because the
   `_ref` twins apply the true activation, they report near-perfect accuracy on
   their own; do not use them for the Stage 3 achievable-accuracy estimate, which
   needs the polynomial in the forward pass.

2. **Write three files** in your project directory (the current working
   directory by default):
   - `shared.niob` — `Instance` struct (per-profile `ring_dim`, depth, sizes),
     directory-layout helpers, `wire` types.
   - `client.niob` — `scheme` block, `requires`, then `@client` stages:
     key generation, input encryption, decrypt-and-verify.
   - `server.niob` — `@server @stage(...) @hardware(cache_key: [...])` compute
     stage(s) plus shared circuit functions.

3. **Compile and build in your project directory.** From your project
   directory, run the cross-compiler against your `.niob` files, emitting the
   generated C++ into your project (`<niobium-client>` is `/opt/niobium-client`
   in the FHE-dev image, or `$NIOBIUM_CLIENT_DIR` for a local build). `nbc` runs
   as a module on `PYTHONPATH`, not as a script path (its package-relative
   imports make `python3 .../nbc.py` fail with `ImportError`):
   ```
   PYTHONPATH=<niobium-client>/dsl_fhe python3 -m xcomp.nbc compile \
       shared.niob client.niob server.niob --outdir nb_out
   ```
   The generated `nb_out/` is a self-contained CMake project. Build it with an
   explicit client root, since `nb_out/` discovers the SDK by walking its parent
   directories and that fails when `nb_out/` is a sibling of the checkout (the
   submodule layout) rather than a descendant:
   ```
   cmake -S nb_out -B nb_out/build -DNIOBIUM_CLIENT_ROOT=<niobium-client> \
       && cmake --build nb_out/build -j
   ```
   Then run the stage binaries in order and verify against the plaintext
   reference.

4. **Iterate with the compiler's feedback**: run `PYTHONPATH=<niobium-client>/dsl_fhe
   python3 -m xcomp.nbc check shared.niob client.niob server.niob` from your
   project directory for parse/semantic checks; aim for `0 warnings, 0 errors`,
   then confirm numerics with the end-to-end run above.

5. **ML workloads: ground truth first, then sweep.** Require a full plaintext
   model implementation and a representative test set (Stage 3 — firm, not
   advisory). Then run the security-vs-accuracy sweep: vary (Chebyshev
   `degree:`, `precision:` (q_i), `depth:`, `ring_dim`) and measure
   end-to-end model accuracy at each point. The compiler's params note shows
   where each configuration sits on the security frontier; the generated
   `_ref` reference twins give each sweep point's accuracy (vs. the true
   nonlinearities) without running encryption; the encrypted pipeline
   confirms the final choice.

## Worked design↔implementation pairs

All three of this skill's worked examples have complete, tested DSL
implementations under `dsl_fhe/examples/` in niobium-client. Read the design
reference and the DSL code side by side:

| Design reference | DSL implementation (`dsl_fhe/examples/`) |
|---|---|
| `example-set-membership.md` | `set-membership/`: exact + Soundex profiles, squared distance + iterated squaring, ~180 lines of `.niob` plus a small Python encoding harness. Run with `make test-set-membership` |
| `example-fetch-by-similarity.md` | `fetch-by-similarity/`: Chebyshev threshold comparison, slot replication, running sums, and payload extraction as shared functions in `server.niob` (~590 lines of `.niob`); `harness/run.py` generates the dataset, orchestrates the pipeline, and verifies the extracted payloads against a cleartext reference. Run with `make test-fetch` |
| `example-network-intrusion-detection.md` | `fhe-NetworkMonitor/`: the autoencoder ensemble and anomaly detector as shared functions in `server.niob` with Chebyshev-approximated sigmoid/tanh; the binary KitNET model loader is generated from the `KitNETModel` struct declaration; feature-major packing is one ciphertext per feature column. `make test-nid` runs against generated stub model/assets |

For set membership, each design decision in `example-set-membership.md` maps to a
code location:

| Design decision (this document) | DSL code |
|---|---|
| Name/Soundex encoding (Layer 1) | `harness/encode_names.py` — plaintext preprocessing, outside the circuit |
| Column-major packing (Layer 2) | `client.niob` `encrypt_query` — one ciphertext per character position via `qmat[0..n_slots, pos]` column slices |
| Squared distance + iterated squaring (Layer 3) | `server.niob` `compute` — `diff * diff` accumulation, `1 - acc/C`, K-round squaring loop |
| Slot aggregation (Layer 3) | `ct_t \|> slot_sum(inst.n_slots)` |
| Depth budget 2 + K | `Instance.depth` per profile + `scheme.override(depth: inst.depth)` |
| Exact vs. Soundex profiles | `Profile` enum: Exact (L=20, K=16, depth 18), Soundex (L=4, K=14, depth 16) |
| Four-program protocol (Layer 4) | `@stage` functions: `key_generation`, `encrypt_query`, `compute`, `decrypt_verify` |

## Pitfalls specific to the DSL (current state)

1. **Encrypted-ness is fully structural — names carry no meaning.** The
   compiler classifies ciphertexts from annotations, builtin/user-fn return
   types, let-binding flow, loop elements, combinator-closure params, wire
   fields, and destructured tuples. There is no name heuristic: a variable
   the flow cannot resolve is treated as plaintext, and if it was actually a
   ciphertext the generated C++ fails to compile (never silently wrong). The
   fix is always an annotation (`let x: enc<vec<f64>> = ...`).

2. **Wire layouts are field-type-driven — names carry no special meaning.**
   Every wire serializes the same way: `enc<T>` → `{field}.bin`,
   `vec<enc<T>>` → `{field}_<i>.bin`, `vec<vec<enc<T>>>` →
   `batchNNNN/{field}_NNNN.bin`; a wire carrying a `CryptoContext` field (any
   name) gets the canonical `cc/pk/mk/rk` key layout; a `from:`/`to:` path
   naming a `.bin` file addresses a single-enc-field wire directly. Name your
   wires whatever fits the domain.

3. **One static `scheme` block per application.** Per-instance variation goes
   through `Instance` fields + `scheme.override(depth: ...)` /
   `scheme.override(security: not_set)` inside the keygen stage.

4. **Loops with runtime bounds defeat static depth tracking.** An iterated
   squaring loop `for r in 0..inst.k { t = t * t }` has data-dependent depth;
   the compiler's depth warnings are best-effort. Keep the Stage 5 depth
   budget arithmetic in a comment next to the `Instance` definition.

5. **`@hardware` cache keys gate record/replay.** A recorded trace is reused
   when the `cache_key` values match; if inputs change under the same key,
   delete the recorded program directory (`*_workload_*`,
   `fhetch_driver_source_*`) to force a fresh record.

6. **Generated keygen is not yet minimal.** The codegen may emit rotation /
   `EvalSum` (automorphism) keys the design's `requires { add, mul }` does not call
   for, which can substantially enlarge the server key bundle. This is a current
   codegen limitation, not a design error; if bundle size matters, note it and keep
   `requires { ... }` and `slot_sum` usage as tight as the circuit allows.

7. **`load_matrix` picks its reader from the literal call argument, not the runtime
   path.** The codegen selects the text reader only when the argument *expression*
   contains `.txt`/`.csv`; a path returned by a helper (e.g. `load_matrix(model_file(inst), ...)`)
   hides the extension and silently falls back to the **binary** reader, so a text
   file is read as garbage doubles that still run and serialize cleanly (a silent
   wrong answer, not a crash). Pass a literal `.txt`/`.csv` argument, or ship the
   matrix as binary `.bin` so the binary reader is correct. Treat it as a hard rule.

## What still requires raw OpenFHE

For these, follow `implementing-with-openfhe.md` for the OpenFHE you write: a
whole-app switch, or hand-written C++ behind an `extern_call` when the rest of the
app fits the DSL. Reach for this only once the DSL genuinely cannot express what
you need. The generated `nb_out/` is OpenFHE too, so that reference also helps you
read or debug it; do not hand-edit `nb_out/`, since it regenerates on recompile.
Commit `nb_out/` so a reviewer can read the generated circuit, and note in the README
that it is a snapshot the build regenerates from the `.niob` sources with the image's
`nbc`, not pinned to a container version.

- **BFV / BGV** — the codegen targets CKKS only.
- **Transciphering** (Stage 5 output-integrity dual output) — no DSL
  construct; implementable via `extern_call` to hand-written C++ if the
  rest of the app fits the DSL.
- **Threshold / multi-party keys**, **bootstrapping**, **interactive
  multi-round protocols** — not expressible; the DSL's model is
  one-pass client → server → client.
