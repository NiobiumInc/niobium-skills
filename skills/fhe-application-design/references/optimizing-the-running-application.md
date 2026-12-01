# Optimizing the running application (Stage 11)

This reference is the detail behind **Stage 11**. It assumes the application
already works end to end: the Fog (or simulator) run reproduces the faithful twin
within the Stage 7 tolerance, the two-process demo stands, and the Stage 9
documents are closed out. Nothing here is a correctness fix. Every item trades
something the user can see (bytes on the wire, seconds, gigabytes on the server)
for something the design has to pay (depth, server work, a new key, a new
dependency), and the point of this reference is to make each trade legible and
each result re-verified.

Contents:
- [The discipline: measure, change one thing, re-validate](#the-discipline)
- [Where the bytes are (a sizing model)](#where-the-bytes-are)
- [A. Shrinking the key material](#a-shrinking-the-key-material)
- [B. Shrinking the per-request upload](#b-shrinking-the-per-request-upload)
- [C. Shrinking the per-request download](#c-shrinking-the-per-request-download)
- [D. Serialization and transport](#d-serialization-and-transport)
- [E. Compute-side optimizations](#e-compute-side-optimizations)
- [The candidate table and the choice](#the-candidate-table-and-the-choice)
- [The optimization ledger](#the-optimization-ledger)
- [Explaining the trades to the user](#explaining-the-trades-to-the-user)

## The discipline

Three rules keep an optimization pass from turning a working application into a
broken one.

**Measure before choosing.** `run_test` already prints the boundary sizes
(keys, input ciphertexts, output ciphertexts), per-stage timings, and peak server
memory. Those numbers are the baseline ledger. Read them, find the largest cost
that matters to this deployment (a one-time key transfer is a different problem
from a per-request upload), and attack that. Do not start from the list of
techniques; start from the measurement. Many optimizations shrink a number that
was never the bottleneck.

**Change one thing, behind a switch.** Implement each optimization so the
unoptimized path stays runnable (a flag on `encrypt`/`server`, or a build option)
until the optimized path has been validated. Two reasons: the baseline is the
comparison for the before/after numbers, and when an optimized run fails you
need to know whether the optimization or something else broke it. Land one
optimization, re-validate, record it, then start the next.

**Re-validate to the same bar, every time.** An optimization that changes what
crosses the wire, at what level, or under what encryption changes the noise the
circuit sees. So each one re-runs the full gate: `run_test --cpu`, `--sim`, and
the Fog run, each reproducing the twin within the recorded tolerance with zero
decision flips, plus the two-process demo (the server home still contains no
secret key; whatever new material the optimization sends to the server is
listed and justified). Any optimization that fails this gate is reverted, not
tuned around.

## Where the bytes are

At ring dimension N = 2^16 with 64-bit RNS limbs, one ciphertext **limb pair**
(both polynomials, one prime) is 2 × 65,536 × 8 B = **1 MiB**. Everything below
is a multiple of that:

| object | size | notes |
|---|---|---|
| fresh ciphertext, depth d | (d + 1) MiB | depth 12 → 13 MiB; depth 25 → 26 MiB |
| ciphertext at 1 limb | 1 MiB | the floor for anything decryptable |
| public key | (d + 1) MiB | same shape as a fresh ciphertext |
| one evaluation key (relin or one rotation) | ≈ dnum × (d + 1 + p) MiB, p = special primes (Stage 6's logQP formula) | dnum 3, depth 12 → 3 × (13 + 4) = 51 MiB, as measured; leaving out p reads ~25% low |
| bootstrapping keys | many rotation keys | commonly hundreds of MiB to GiB; the dominant server-side key cost |
| the plaintext behind one full ciphertext | 32,768 × 8 B = 256 KiB | what a 13 MiB input actually carries |

So a batched application that ships one ciphertext per feature at depth 12 is
sending ~50× the plaintext size per feature column, and a rotation-heavy circuit
can ship more key material at setup than it will ship ciphertext in a week of
requests. Which of those matters is the deployment's call, which is why the pass
starts from the measurement.

## A. Shrinking the key material

Key material is a **setup** cost: it ships once per key pair and is reused for
every request. Optimize it when setup bandwidth or server key memory is the
constraint, or when keys rotate often (Stage 1 question 3).

### A1. Ship only the keys the circuit uses

Already the rule from Stage 6, restated because it is the cheapest win: generate
rotation keys for exactly the rotation amounts the circuit performs, not for
every power of two. A column-major linear layer needs none. Confirm by reading
the key list `keygen` writes against the rotations the server calls. (The
opposite move, deliberately routing many rotation amounts through a small set
such as the powers of two, is A6. What A1 rules out is generating keys that
nothing uses.)

### A2. Seed-expanded evaluation keys

Each evaluation key is a set of RLWE samples of the form (b, a), where every `a`
is a uniformly random polynomial that is public by construction. A deterministic
cryptographic PRNG can regenerate each `a` from a short seed, so the client can
serialize **only the `b` halves plus one seed** and the server expands the `a`
halves on arrival. This halves every evaluation key, the public key, and
(see B3) a secret-key-encrypted ciphertext.

**This does not need library support, but it is not only a PRNG.** Mainline
OpenFHE does not expand keys from a seed (issue
openfheorg/openfhe-development#978 is open and milestoned for a later release)
and niobium-client does not add it, so check the installed SDK for a seeded API
first. Without one, the application can still do it, with one consequence that
shapes the whole design: the library samples `a` *inside* key generation and
derives `b` from it, and there is no hook to hand in your own `a`. So the server
can only regenerate what the client chose, and the client can only choose it if
the client computed `b` against it. **The application must generate every seeded
object itself**, in `keygen`, from public API; reconstruction on the server is
the easy half.

**Let the library compute `b`; only supply `a`.** OpenFHE's multiparty
overloads exist to reuse a prior party's `a`, and they work just as well with a
seeded one, so nothing has to be transcribed: enable `MULTIPARTY`, then
`MultipartyKeyGen(placeholderPk, false, /*fresh=*/true)` with a placeholder
public key whose second element is the seeded `a` returns a key pair whose
`b = e − a·s` the library computed (with `fresh = true` it does not add the
placeholder's `b`); `MultiKeySwitchGen(sk², sk, ekWithA)` returns the
relinearization key with `ekWithA`'s seeded `a` vector; and
`MultiEvalAutomorphismKeyGen(sk, mapWithA, indices)` does the same per rotation
(these call `KeySwitchGen(old, new, ekPrev)`, which takes `a` from `ekPrev`
instead of sampling). The encrypted-search browser client did it this way. The
transcription recipe below is still worth knowing — it is what `fhe-seedkey-lab`
checks, and it is the fallback on a build without the multiparty feature. A
ready-made header exists too: `NiobiumInc/niobium-fhe-client-js` ships
`seeded_keys.h` (namespace `nbseed`: `ExpandA`, `GenerateSeededAutomorphismKeys`,
`RebuildSeededAutomorphismKeys`, ChaCha20 from a 32-byte seed, one stream per
(automorphism index, digit, tower)) and `ciphertext_transport.h` for seeded
ciphertexts; copy both ends from the **same commit**, because the stream
assignment is the wire format.

Per object, when doing it by hand:

- *Public key.* Sample `a` from the application's seeded expander over the
  public-key parameters, sample `e` from the library's discrete Gaussian, set
  `b = −a·s + e` (the secret key exposes its polynomial and `DCRTPoly` has the
  arithmetic), and install both with `SetPublicElements`.
- *Relinearization and rotation keys.* The real work. A hybrid key-switching key
  is a vector of (`b`, `a`) pairs, one per digit, over the **extended modulus
  Q·P**, not over Q: the expander must produce limbs for every prime in both
  chains, and each digit's `b` carries the digit-decomposed old key scaled by P.
  The formula is a few dozen lines in the library's hybrid key-switch
  generator; transcribe it faithfully and install the vectors with
  `SetAVector` / `SetBVector` on the key object. Budget a few hundred lines
  including tests.
- *Server side.* Deserialize the `b` halves and the seed, re-run the same
  expander, install the `a` halves with the same setters, and use the key as
  usual.

**The evidence: `fhe-seedkey-lab`, shipped in the FHE-dev image.** This is not
a design on paper. The image carries a probe (`environment/seedkey_lab.cpp`) that
does the whole recipe for the installed OpenFHE build — public key, relin key,
and rotation keys with `a` from a seeded Blake2 engine and `b` from the formulas
above — ships only the `b` halves plus the seed, re-expands on the "server", and
checks three things: that the expanded `a` polynomials are bit-identical, that
recomputing `b` from the *library's own* `a` differs from the library's `b` by
noise only (a formula-transcription check, per key kind), and that a known
vector rotates and squares correctly under every combination of library and
application keys and ciphertexts. Measured on the v0.14.0 image at N = 2^16,
HEStd_128_classic, depth 12, dnum 3, five rotations: every expansion
IDENTICAL, every key kind's formula difference ≈ 2^4 (noise), all four
ciphertext/key combinations at max error ≈ 6×10⁻⁸ (the library floor), and
sizes at exactly 50%: public key 13 → 6.5 MiB, relin 51 → 25.5 MiB, five
rotation keys 255 → 128 MiB. The same source passes against upstream OpenFHE
1.5.1 and 1.4.2. One version-dependent fact the lab surfaced: on OpenFHE 1.4.x
the default `PREMode` is `INDCPA`, so the **public key lives over the extended
modulus Q·P**, not Q (1.5+ defaults to `NOT_SET`, where it lives over Q). An
application building its own public key must extend `s` to the public-key
parameters the same way key switching extends the new secret; the lab does,
and its optional ninth argument `pre=1` exercises that mode on any version.
Run it before relying on A2 and after every SDK upgrade:

```bash
docker run --rm ghcr.io/niobiuminc/fhe-dev:latest fhe-seedkey-lab                 # toy ring, seconds
docker run --rm ghcr.io/niobiuminc/fhe-dev:latest fhe-seedkey-lab 45 55 12 65536 3 1,2,4,8,16 7 1   # production-shaped
```

A `SEEDKEY PASS` is the green light; a `DIFFERENT` line is a wire-format bug, a
`NOT noise` formula line is a transcription mismatch for this library version,
and a `DECODE FAIL at rot…` with a clean relin is the pairing pitfall below.

Eight pitfalls, each of which has turned a "simple" seeded-key implementation
into either a leak or silent garbage (the eighth is the one the lab caught on
its first run):

1. **Never seed the library's own PRNG.** OpenFHE has one global engine that
   also draws the secret key and every error term; seeding it with a public
   seed would reveal `s` and `e`. The expander for `a` is a *separate* PRNG
   that touches nothing else. The library's Blake2 engine class can be
   instantiated with an explicit seed and counter and documents that the same
   seed and counter reproduce the same stream, which makes it a reasonable
   choice for the `a` stream specifically.
2. **Uniform modulo each prime, without bias.** Each limb is a different
   ~60-bit prime. Reduce random words by rejection sampling (or a wider
   reduction), and fix the limb order and coefficient order once. Both ends
   must produce identical words, so the expansion procedure is part of the
   wire format, not an implementation detail.
3. **Sample directly in evaluation (NTT) form.** The library samples `a` in
   NTT form; uniform in NTT form is the same distribution as uniform in
   coefficient form. Doing the same avoids a transform and one more thing to
   disagree about.
4. **Key generation stays in the client home.** It now runs in application
   code, so it belongs in `keygen` under the same no-secret-key guard the
   server enforces; the server program never gains a code path that touches
   `s`.
5. **Validate identity, then function, then the gate.** Hash the expanded `a`
   vectors on the server and compare against the client's hash before use. Add
   a unit test that a library-produced ciphertext key-switches and decrypts
   correctly under the application-built keys. Only then run the normal Stage
   11 gate. A wire-format mismatch produces garbage, not an error.
6. **Pin the library version.** The key-switching formula tracks the hybrid
   key-switch implementation; re-run the identity test on every SDK upgrade.
7. **Expand before the trace.** The Fog trace carries evaluation keys, so the
   safe default is to expand on the CPU server before recording; whether the
   Fog can consume seeded keys directly is a question for the Niobium client.
   On a FIDESlib/CUDA server, **retag every rebuilt key to the map's tag**: the
   multiparty generator gives each key the permuted secret's fresh tag, the
   CPU path never reads a key's own tag so nothing shows, but the CUDA engine
   files each key under its own tag and the query then fails with "rotation
   index not found" after an audit that saw every key.
8. **Get the rotation-key pairing right.** A rotation key for automorphism
   index g is `KeySwitchGen(old = s, new = s(X^(g⁻¹)))`, because the library
   key-switches *first* and applies the automorphism afterwards. The natural
   transcription, `s(X^g) → s`, produces keys that expand identically, pass
   every identity check, and decrypt to garbage on the first rotation while
   the relinearization key (`s² → s`) works. The lab's per-key formula check
   is what separates the two in seconds.

- **Saves:** ~50% of all key material and of the public key.
- **Costs:** application-owned generation of the seeded objects (small for the
  public key, a few hundred lines plus tests for key-switching keys); one PRNG
  expansion per key on the server at load time (fast, once); a documented
  expansion procedure as part of the wire format.
- **Needs:** either a seeded API in the installed SDK, or the application-owned
  generation above. Nothing from the library beyond its public setters and
  polynomial arithmetic.
- **Security:** none lost. The `a` halves are public already; the seed is
  public too. The expander must be a cryptographic PRNG, separate from the
  library's (pitfall 1), and the seed fresh per key generation.
- **Re-validate:** `fhe-seedkey-lab` at the application's own parameters
  first (it is the identity hash, the formula check and the key-switch unit
  test from pitfall 5 in one run), then the normal gate. `--sim-full`'s
  ring-level identity check confirms the expanded keys drive the same
  computation on both paths.

### A3. Fewer, larger key-switching digits

`dnum` is a direct dial on evaluation-key size: fewer digits means smaller keys
at the cost of a larger special modulus (which eats into the security ceiling)
and more noise per key switch. `references/performance-and-packing.md` §4
covers the trade; the Stage 0 hardware envelope caps what fits. Treat it as a
parameter change, which means re-running the Stage 6 decode-safety arithmetic
before the gate.

### A4. Hierarchical rotation keys (the server derives most of them)

A2 halves each rotation key; this halves nothing per key but cuts **how many
keys the client has to generate and send at all**. Lee, Lee, Kim and No,
*Rotation Key Reduction for Client-Server Systems of Deep Neural Network on
Fully Homomorphic Encryption* (IACR ePrint 2022/532,
https://eprint.iacr.org/2022/532), make rotation keys hierarchical: the client
generates and ships only a small **base set** of rotation keys, and the server
derives every other rotation key the circuit needs from the public key and
that base set, once, at setup. The derivation is public-key work on public
material, so no secret leaves the client. Reported on ResNet-18 under CKKS: the
full key set drops from 115.7 GB to 2.91 GB with a two-level hierarchy (client
key generation from 145 s to 3.7 s) and to 1.54 GB with three levels (1.9 s).
The two-level variant leaves the homomorphic operations on ciphertexts
unchanged; the three-level variant adds some key-switching work.

This is the lever for circuits whose rotation-key set is measured in
gigabytes: BSGS matmuls over many diagonals, deep networks, and **bootstrapping
key sets**, which are rotation keys and therefore derivable the same way. For a
column-major MLP with no rotations there is nothing to derive, and the row
reads "no gain here".

- **Saves:** the client's key generation time and the setup transfer, by one
  to two orders of magnitude on rotation-heavy circuits; composes with A2
  (seed-expand the base set) and A5 (trim the derived keys the server only
  uses late) since the three attack different factors of the same product.
- **Costs:** a one-time derivation pass on the server per key pair (key
  switching, offline); **derived keys carry the noise of their derivation**,
  so a circuit that was noise-marginal re-runs the Stage 6 decode-safety
  arithmetic with the derived keys' noise in the margin; the three-level
  variant also adds key-switching operations per use. Server key memory does
  not shrink: the derived keys still exist on the server, so this helps
  bandwidth and client time, not the device-memory envelope.
- **Needs:** a build. Neither mainline OpenFHE nor niobium-client ships
  hierarchical key derivation as of this writing. The server-side derivation
  follows the paper's construction and installs the derived keys with the same
  setters A2 uses; the client ships the base set and a manifest of which
  rotations the server must derive. Check with Niobium whether the Fog path
  can accept server-derived keys before building.
- **Security:** none lost in the standard model; the base keys and the public
  key are already public, and the derivation uses nothing else. Document in
  Stage 9 that the server now holds a key-derivation step.
- **Re-validate:** a unit test that a ciphertext rotated under a derived key
  equals the same rotation under a client-generated key within noise (this
  bounds the derivation noise directly), then the normal gate on the worst-case
  slot population, since the extra noise is where a marginal decode tips.

### A5. Level-trimmed evaluation keys (ship only the limbs a key switch reads)

A2 and A4 shrink keys by halving or deriving them. This one shrinks a key by
**omitting the limbs the circuit never reads from it**. A hybrid key-switching
key is generated over the full modulus Q·P, but a key switch performed on a
ciphertext at level ℓ reads only the key's Q limbs that are still alive at that
level (the first `sizeQℓ` of them), the P limbs, and only the digits that still
exist at that width. In OpenFHE this is literal: `EvalFastKeySwitchCoreExt`
indexes the key with `i` for `i < sizeQℓ` and with `i + (sizeQ − sizeQℓ)` for the
P limbs, and loops over `digits->size()` digits: with α = `numPerPartQ` =
sizeQ/dnum towers per digit, a ciphertext with L towers left reads ⌈L/α⌉
digits, and within each only towers [0, L) plus the P towers. Every other limb
of the key is dead weight on the wire. So a rotation key that the circuit only ever applies
to a **narrow** ciphertext, late in the circuit, can be shipped with just the
towers that key switch reads, and the server rebuilds a full-shape key with
zeros in the omitted positions, which the indexing above never touches.

This came out of the encrypted-search app's browser client (branch
`feat/web-client`, `common/seeded_keys.h`, the `NBSK` blob in
`docs/PROTOCOL.md`): the circuit's packed gather runs its four rotations on the
sharpened selector, a ciphertext with three towers left, so those four keys were
trimmed from 42 MiB each to 5 MiB (one digit × (3 + 7 P) towers × 65,536 × 8 B
at ring 2^16, depth 13, dnum 2; 168 → 20 MB, ~8×), while the nine keys the
scoring circuit applies to wide ciphertexts stayed full width. The whole key
set at 13 rotations went 602 → 265 MB (relin 42 + rotations 189 + 20 + public
key 14), against 343 MB for the same keys seeded but untrimmed. It composes with
A2: ship the `b` halves of the kept towers plus the seed, and regenerate `a` for
the kept towers only. Re-expansion on the server measured 0.7–0.9 s for nine
full-width keys and 0.16–0.3 s for the trimmed ones, single-threaded.

- **Saves:** per trimmed key, roughly (kept towers ÷ total towers) × (kept
  digits ÷ total digits); large for keys used only after most of the depth is
  spent, nothing for keys used on fresh ciphertexts. Rotate-and-sum at the end
  of a deep circuit and the gather/selector rotations of a retrieval circuit
  are the typical winners; a relin key used at every level is not.
- **Costs:** none at run time. A design-time dependency on the circuit's
  **level schedule**, which is the fragile part: the trim is sized from the
  level at which each key switch actually happens, and a circuit change (one
  more rescale, a reordering, FLEXIBLEAUTO moving a rescale) invalidates it
  **silently**. A key trimmed one tower too far does not raise; it produces a
  ciphertext that decrypts to noise.
- **Needs:** a wire format that carries, per key, which towers are present
  (version it), a receiver that rebuilds full-shape polynomials, and an
  **audit at the use site**: the server knows the level at which it performs
  each rotation, so it refuses a key narrower than `sizeQ − level` for that
  rotation, and refuses any trimming of a key it also applies to a wide
  ciphertext. Without a declared level, nothing may be trimmed. The app ships
  the level in its request so the audit has a number to check against.
- **Security:** none lost; the omitted towers are public material the server
  never reads.
- **Re-validate:** a control run with the same keys untrimmed (the browser
  client's `--no-trim`) must produce byte-identical responses; then the normal
  gate. `fhe-seedkey-lab` does not yet exercise trimming, so this row's evidence
  is the app's own control run, not the lab.

**The pitfall that found the rule.** The first trim was sized by counting
squarings and came out one tower short, and the cause is a library fact worth
knowing on its own: under FLEXIBLEAUTO and FIXEDAUTO, an explicit `Rescale` /
`ModReduce` call is a **no-op**; the automatic modes rescale inside the *next*
multiply. So the code's `Rescale` before the gather did nothing, the rotations
ran on the three-tower ciphertext, and keys trimmed to two limbs decrypted to
"approximation error is too high" on every variant while the untrimmed ones
were exact. Size the trim from the ciphertext's width **at the moment of the
key switch**, measured by running the circuit (the app sends that level with
the request) or derived from the level schedule with the next rescale *not*
yet applied; let the server audit it; and on a backend where `Rescale` is real
(FIDESlib), the wider key is still correct. Validation that held: identical
best match, score and verified count against the native client on three
queries at two corpus scales (10k rows on CPU, 262k rows on CUDA), plus the
sibling repository's `tests/test_seeded_keys.cpp`, which checks rebuilt whole
and trimmed keys against the library's own at N = 4096.

### A6. A smaller rotation key set, paid for in extra rotations

A1 drops keys nothing uses. This one drops keys the circuit *does* use.
Rotations compose: rotating by a and then by b is rotating by a + b, modulo the
slot count. So the client can generate keys for a small **key set**, and the
server makes every other shift as a short chain of rotations by keys in the
set. Each key left out saves one key's worth of setup upload, client
key-generation time and memory, and **server key memory**. Each use of a shift
that lost its key costs one or more extra rotations at run time. Nothing new is
needed from OpenFHE, niobium-client or the Fog trace: the keys are ordinary
rotation keys and the chains are ordinary `EvalRotate` calls.

**The trade, written down.** Four inputs, all measurable:

- **The rotation profile.** Every rotation amount k the server performs, with
  c_k, the number of times it runs per server run. Loops count; hoisted and
  plain rotations count together; bootstrapping's internal rotations do not
  (see pitfall 6). Amounts are taken modulo the slot count S.
- **s**, the size of one rotation key: measured (rotation-key file size ÷ number
  of keys) or from the sizing model above, special primes included.
- **t_rot**, the time of one rotation at the application's parameters: the
  baseline run's rotation time ÷ its rotation count.
- **The budget**, from the deployment: a ceiling on the setup upload, in bytes
  or in seconds at the client's link speed (bytes × 8 ÷ bits per second), and
  the Stage 0 device-memory envelope the server's keys must fit in.

For a key set K, let h_K(k) be the fewest rotations by amounts in K that add up
to k modulo S (a breadth-first search over the shifts 0 … S − 1 with K as the
steps; it has no answer if K cannot reach k, and then K is not a valid set).
Then:

- rotation-key upload = |K| × s
- extra rotations per run = Σ_k c_k × (h_K(k) − 1)
- added server time per run ≈ extra rotations × t_rot, plus lost hoisting
  (pitfall 4)

and the choice is **the key set with the fewest extra rotations whose |K| × s
fits the budget**. One key per amount (the A1 set) has no extra rotations and
the largest upload; every other set is a point on the curve between it and a
minimal set. Write the planner as a short script in the application's
`design/` directory next to the slot-level simulation, so the plan is
reproducible and the server reads the plan from the same export as the
diagonals.

**Candidate key sets.** Tabulate these for the profile, with keys, upload and
extra rotations per run, and choose from the table:

| key set | keys | rotations per use of k |
|---|---|---|
| one per amount (A1) | every amount used | 1 |
| drop the rare amounts | drop the keys for amounts used once or twice per run that are the sum of two kept keys | 2 for a dropped amount, 1 otherwise |
| powers of two | 1, 2, 4, …, S/2, only those some amount needs | one per 1-bit of k mod S |
| signed powers of two | ±2^i, from each amount's fewest-term signed binary form (non-adjacent form: 7 = 8 − 1) | usually fewer than powers of two, sometimes more keys |
| powers of two plus the circuit's backward shifts | powers of two, plus the few negative amounts the circuit uses often | 1 for those, bits for the rest |
| mixed | a key for each heavily used amount, a small set for the rest | extra rotations only on the rarely used amounts |

**Plan the rotation program, not the amounts.** The table above prices each use
of an amount on its own, which overstates the cost. Three rewrites of the
circuit's rotation program, all from the skin-lesion app below, turn most extra
hops into rotations the circuit was going to make anyway:

1. **Baby steps from each other.** A BSGS (baby-step/giant-step) layer shifts
   its input by every baby-step amount. Make each shift from an already-made
   shift that is one key away (breadth-first from the set of shifts made so
   far), so shared prefixes are made once. Shifts made directly from the layer
   input stay hoisted.
2. **Giant steps in Horner form.** The giant-step sum y = Σ_j rot(S_j, g_j)
   (S_j is giant step j's partial sum) can run from the largest g down:
   acc = rot(acc, g_j − g_(j−1)) + S_(j−1), then one rotation by the smallest g.
   Evenly spaced giant steps then need **one key** (the gap) and still one
   rotation each.
3. **Chains for evenly spaced shifts.** Rotations of one ciphertext by −d, −2d,
   −3d, … become a chain of −d rotations, each made from the previous one.

Price the profile after these rewrites. The skin-lesion app's first estimate,
made per amount, was 2–5× more rotations. The measured cost of the planned
program was 6% more.

**The evidence: the skin-lesion screening app** (niobium-client
`examples/skin_cancer_screening`: CKKS at N = 2^16, depth 16, dnum 1, 32.5 MB
per rotation key, OpenFHE on one CPU core). Its BSGS convolutions used 125
distinct rotation amounts. With the three rewrites, the measured runs:

| key set | keys | rotation keys | rotations / run | server run | server peak memory |
|---|---|---|---|---|---|
| one per amount (original) | 125 | 4.06 GB | 374 | 74.7 s | 4.65 GiB |
| ± powers of two | 22 | 0.72 GB | 378 | 77.9 s | 1.53 GiB |
| **powers of two, −1, −4 (chosen)** | **17** | **0.55 GB** | **395** | **80.7 s** | **1.45 GiB** |
| powers of two only | 15 | 0.49 GB | 521 (planned, not run) | ~88 s (estimated) | — |

So 7.4× less rotation-key material for 21 more rotations (+6%) and 6 s more
server time (+8%), with client key generation down from 12.0 s to 2.3 s and the
server's peak memory down by two thirds. Fidelity was unchanged: maximum score
difference 3.0 × 10⁻⁷, no decision changed, and `--sim-full` replayed
bit-identically. The last row is the lesson about key choice: powers of two
alone cost 126 more rotations than adding two keys, −1 and −4, aimed at the
circuit's backward shifts (a −4j scatter in the head, and shifts such as
31 = 32 − 1).

Seven pitfalls:

1. **Count, don't read the source.** Most applications compute their rotation
   amounts at run time, and the counts are never in the source. The Stage 7
   slot-level simulation already replays the exact rotation program: count
   every `np.roll` there, keyed by amount modulo S. That is the profile, exact,
   at design time, before any C++.
2. **Reduce amounts modulo S, and generate the amount the code passes.** k,
   k + S and k − S are the same rotation; a multiple of S is no rotation and
   needs no key. With sparse packing (fewer slots than N/2) OpenFHE repeats
   the values across the ring, so composing modulo S still holds, but k and
   k + S are then **different keys**. Merge the aliases in the code, and
   generate the key for the amount the server actually passes.
3. **The plan and the key set are one versioned thing.** The server follows a
   recipe per amount, and the client generates exactly the keys the recipes
   use. Write both from the same export, and have the client record which
   amounts its keys cover, so a model change that changes the set regenerates
   the keys (the skin-lesion client does this). A missing key throws at run
   time. A recipe whose steps do not add up to k gives a wrong shift with no
   error, so check every recipe against `np.roll` in the slot-level simulation.
4. **Chains give up hoisting.** A chain's later hops rotate the previous hop's
   output, so they cannot share the input's hoisted decomposition. Keep the
   shifts made directly from a layer input hoisted and price the rest at full
   cost. The skin-lesion app estimated that hoisting saves about 15% on those
   baby steps, and chaining gives that up.
5. **Each extra rotation is a key switch.** It uses no level but adds a little
   noise. It was invisible in the skin-lesion app; a noise-marginal design
   re-runs the Stage 6 decode-safety arithmetic.
6. **Bootstrapping keys are separate.** `EvalBootstrapKeyGen` makes its own
   rotation keys from the level budget, and this entry does not touch them;
   the {3,3} level budget and A4 do. Not yet measured: whether some of the
   application's amounts are already among the bootstrapping keys.
7. **Plan the set before trimming keys (A5).** A key that any use applies to a
   wide ciphertext cannot be trimmed, and a smaller set shares each key across
   more uses. Choose K first, then trim the keys whose every use is late.

- **Saves:** setup upload, client key-generation time and memory, and server
  key memory, all in proportion to |K|. Large when the circuit uses many
  amounts (BSGS matmuls, convolutions); nothing when it uses few
  (rotate-and-sum over the powers of two is already a minimal set) or none
  (column-major layers).
- **Costs:** Σ c_k (h_K(k) − 1) rotations per run, each a key switch, so server
  time on every request; the hoisting given up on chained hops; a rotation
  plan the server follows that has to stay in step with the client's keys.
- **Needs:** nothing from the SDK. A planner script, the server following its
  recipes, `keygen` generating the plan's set, and the rotation profile from
  the slot-level simulation.
- **Security:** unchanged; the same kind of key, fewer of them.
- **Re-validate:** the slot-level simulation replaying the planned program
  must still reproduce the twin bit-exactly; then the normal gate. Record
  rotations per run and server time in the ledger, since this row spends
  them.

**Against A4.** Both cut how many keys the client sends. A4 adds no rotations
per request but needs a build, adds derivation noise, and leaves server key
memory unchanged. A6 needs no build and shrinks server memory too, but costs
server time on every request. In candidate-table option (b) A6 falls under
rule 3: it buys setup transfer with server time, so it is applied only if the
user said server time does not bind; otherwise present it with its measured
cost. When a few amounts carry most of the uses and many others are used once,
the mixed set is nearly free and worth presenting either way.

## B. Shrinking the per-request upload

The per-request upload is the cost that scales with usage, so it is usually the
one worth the most engineering. The options below are ordered from free to
project-sized.

### B1. Level-matched inputs (free; do this first)

A fresh ciphertext carries every limb in the context, but the circuit only needs
as many levels as it will consume before its first refresh (or before it ends).
In a tight non-bootstrapped design those are the same number and there is
nothing to gain. In a **bootstrapped** design they are very different: the
context may hold 25–30 limbs so that bootstrapping fits, while the first segment
consumes 8. Encode each input at the level the first segment actually starts
from, and the input ships with 9 limbs instead of 26.

In OpenFHE the encoder takes the level directly:
`cc->MakeCKKSPackedPlaintext(values, /*noiseScaleDeg=*/1, /*level=*/L)`; the
ciphertext encrypted from that plaintext has `depth − L` levels left. The server
circuit is unchanged; it already expected its input at that level if the
segmentation from Stage 6 was honored.

- **Saves:** (26 − 9)/26 ≈ 65% of the upload in the example above; nothing in a
  tight design.
- **Costs:** nothing at run time. One design-time check: the level must leave at
  least the first segment's depth plus the one-level pessimism margin from
  Stage 6, or the first refresh fires early (or the circuit overflows).
- **Needs:** nothing new.
- **Re-validate:** the normal gate. Compare the first refresh's measured level
  against the plan.

### B2. Fully depleted inputs, bootstrapped on arrival

Push B1 to its limit: ship every input at **one or two limbs** and have the
server bootstrap each input ciphertext before the circuit runs. The upload drops
to ~1–2 MiB per ciphertext regardless of circuit depth.

- **Saves:** (d + 1) MiB → 1–2 MiB per input ciphertext; at depth 25 that is
  ~92%.
- **Costs:** one bootstrap per input ciphertext per request (seconds to tens of
  seconds each on CPU; the Fog's bootstrapping throughput is what makes this
  practical), **bootstrapping keys on the server** (hundreds of MiB to GiB, once,
  which can erase the saving for a server that was not already bootstrapping),
  and the bootstrap's own noise and constraints from Stage 6: the input
  magnitude must be ≲ 1 (fold input scaling into the first plaintext operand),
  the refresh error is a measured quantity (run `fhe-boot-lab` at the exact
  parameters), and `first − scaling` must respect the correction factor.
- **Needs:** bootstrapping support on the deployment target (the Stage 0
  profile table), a context configured for bootstrapping (`FHE` feature,
  `EvalBootstrapSetup`, `EvalBootstrapKeyGen`), and SPARSE_TERNARY or another
  secret distribution the lab has shown clean at your scaling.
- **Security:** unchanged.
- **Re-validate:** the twin now needs a per-input refresh noise term (the Stage 7
  tolerance was derived without one), then the normal gate. Confirm with the
  instrumented-decrypt debug mode that the post-bootstrap input matches the
  plaintext within the lab's measured error before trusting the end-to-end
  number.

Use B2 only when the server already bootstraps (the keys are then free) or when
the per-request upload is the binding constraint and the one-time key transfer
is not. For a design that never bootstraps, B1 and B4 are the honest options.

### B3. Secret-key encryption of inputs

The client holds the secret key, so it can encrypt inputs with it instead of
with the public key. A secret-key encryption is (−a·s + e + m, a) with `a`
uniformly random, which means it is exactly the shape A2 compresses: with seed
expansion, the client ships **one polynomial plus a seed** per ciphertext, half
the size.

As with A2, the library's `cc->Encrypt(keys.secretKey, pt)` samples its own `a`,
so the application builds the seeded ciphertext itself, and this is the easiest
of the seeded objects. The reliable recipe: encrypt the plaintext once normally
to get a **template** ciphertext with correct metadata (level, noise scale
degree, scaling factor, slots), then replace its two elements with `a` from the
seeded expander (one seed per ciphertext, or one seed plus a per-ciphertext
counter) and `b = −a·s + e + m`, where `m` is the encoded plaintext's polynomial
and `e` is fresh library Gaussian noise. The ciphertext class exposes
`SetElements` and setters for every metadata field. The server rebuilds `a`
from the seed, installs it, and proceeds. All eight A2 pitfalls apply,
especially the first: the expander is never the library's global PRNG, which
also draws `e`. One rule is specific to ciphertexts and is a **leak if
broken**: one seed per *key set* is fine, since the nonce separates index,
digit and tower, but **every seeded ciphertext needs a fresh seed**. Two
ciphertexts under one key that share an `a` reveal the difference of their
plaintexts to anyone holding both. The public-key path of `fhe-seedkey-lab` exercises this exact
formula (`b = −a·s + e`, plus `m` here), so a passing lab covers B3's
arithmetic as well.

- **Saves:** 50% of the upload, but **only together with A2's expander**;
  without seed expansion both halves still ship and nothing is gained.
- **Costs:** the application-built encryption path (small, given the template
  trick) and a per-ciphertext seed or counter on the wire. The `encrypt`
  program must now hold the secret key. In the four-program split it already
  lives in the client home beside `decrypt`, so the trust boundary is
  unchanged, but the Stage 9 document must say that `encrypt` is a
  secret-key-bearing program.
- **Needs:** the A2 expander and wire format.
- **Re-validate:** the identity hash on the server, a unit test that the
  application-built ciphertext decrypts to the plaintext within fresh-encryption
  noise, then the normal gate. The fresh noise of a secret-key encryption is
  smaller than a public-key one, so nothing tightens.

### B4. Hybrid FHE: symmetric input transciphering

The largest reduction available, and the largest project. The client encrypts
its inputs with an **FHE-friendly symmetric cipher** under a short symmetric key
K, which costs about plaintext size (ciphertext expansion of 1.2–1.5× for the
CKKS-oriented ciphers), and ships those compact ciphertexts plus **one FHE
ciphertext of K** per session. The server homomorphically evaluates the
cipher's decryption, turning the symmetric ciphertexts into ordinary FHE
ciphertexts of the inputs, and then runs the circuit as before. The upload for a
32,768-value column drops from (d + 1) MiB to roughly 300–400 KiB, a 30–60×
reduction at typical depths.

This is the input-side mirror of the output-integrity transciphering already in
Stage 5, with the same family of ciphers:

| cipher | designed for | decryption depth | notes |
|---|---|---|---|
| Rubato | CKKS via the RtF framework | 2–5 levels (block size 16–64) | expansion ≈ 1.26–1.31; the usual CKKS choice |
| HERA | CKKS via the RtF framework | ≈ 4–5 levels | expansion ≈ 1.23–1.54 |
| Pasta | BFV/BGV (integer) | ≈ 5 levels | integer scheme only; not a CKKS cipher |

- **Saves:** 95–98% of the per-request upload. The per-session key ciphertext is
  one ordinary ciphertext.
- **Costs:** the cipher's decryption depth is added to the circuit's depth budget
  **in front of** the application circuit, so the Stage 6 parameter sizing moves
  (a 12-level circuit with a 5-level cipher is a 17-level design, with everything
  that implies for logQ and N); the server does extra work per request (the
  decryption circuit, which for RtF-style ciphers on CKKS involves an integer
  evaluation layer and a real-to-finite-field conversion, not a plain CKKS
  polynomial); and the client gains a symmetric-cipher implementation with a
  nonce/IV discipline (a keystream must never be reused across requests).
- **Needs:** an implementation. As of this writing neither mainline OpenFHE nor
  niobium-client ships a transciphering layer, so this is a build, not a
  configuration: the cipher's reference code on the client side and its
  homomorphic decryption circuit on the server side, both validated against each
  other in plaintext first (a twin of the cipher) before they meet the
  application circuit. Budget it as a sub-project with its own Stage 7-style
  gate. Check with Niobium whether a supported implementation exists for the
  target before building one.
- **Security:** the symmetric key travels only under FHE; the symmetric
  ciphertexts are as strong as the cipher at its parameter set (use the
  published 128-bit parameters). Document the nonce scheme in Stage 9. If the
  application also uses output-integrity transciphering, keep the two keys and
  nonce spaces separate.
- **Re-validate:** the transciphering layer is exact arithmetic in principle but
  it consumes levels and adds noise, so the twin must model it (or at least its
  noise and level consumption) before the Stage 7 tolerance is reused. Then the
  normal gate, plus a direct check that the server's decrypted-under-FHE inputs
  match the client's plaintext inputs within noise.

Choose B4 when the per-request upload is the dominant, recurring cost and the
depth budget has room for the cipher. Choose B2 when the server already
bootstraps. Choose B1 always.

## C. Shrinking the per-request download

The result ciphertext is already smaller than the inputs because the circuit
consumed levels, but it is rarely at the floor.

### C1. Compress the result to one limb before returning it

OpenFHE's `cc->Compress(ct, /*towersLeft=*/1)` drops every limb the decryptor
does not need, leaving a 1 MiB ciphertext regardless of where the circuit ended.
The niobium-client examples already do this (`server.cpp` in `examples/mult`,
`examples/simple_ops`, `examples/plaintext_add`: "decrypt needs only the last
tower"). Make it the last server operation, after any final bootstrap.

- **Saves:** (L_out + 1) MiB → 1 MiB per output ciphertext.
- **Costs:** none at run time. Note the precondition in the API: `towersLeft`
  must be at least the ciphertext's noise scale degree, so compress after the
  final rescale (FLEXIBLEAUTO handles this; with manual scaling, rescale first).
- **Needs:** OpenFHE ≥ 1.1 (present in the image).
- **Re-validate:** the normal gate. The decode margin at one limb is the Stage 6
  inequality with `depth − levels = 0`; a result that only decoded because it had
  spare limbs will fail here, which is a real finding about the design, not
  about Compress.

### C2. Return less

Covered in Stage 5 and restated: emit a margin instead of a pair of logits, emit
normalized outputs and apply any physical scale at the client, and pack several
outputs into one ciphertext's slots when the packing allows it. Each halves or
better the download for free.

## D. Serialization and transport

- **Binary serialization only.** OpenFHE's `SerType::JSON` is several times the
  size of `SerType::BINARY` for the same object; the four programs should already
  use BINARY, so confirm it rather than assume it.
- **Bit-pack limbs at the modulus width; do not entropy-code them.** Two
  different things hide under "compress the bytes". An RNS limb's coefficients
  are uniform modulo a prime of width *w* bits but are serialized as 64-bit
  words, so packing each tower's coefficients at ⌈log₂ qᵢ⌉ bits is a
  deterministic, lossless saving of (64 − w)/64: ~30% for 45-bit scaling
  primes, ~22% at 50 bits, ~6% for 60-bit first and P primes, and the blend
  of a real chain lands in between. The encrypted-search browser client's
  query is the measured chain: 14.68 MB as a public-key ciphertext, 7.34 MB
  seeded under the secret key (B3, one polynomial in 64-bit words), 5.90 MB
  with that polynomial bit-packed at 60 bits for the first tower and 50 for
  the rest (`common/ciphertext_transport.h`), the extra 20%.
  It applies to every polynomial on the wire, keys and ciphertexts alike,
  composes with A2/A5/B3, costs a trivial pack/unpack pass, and needs a
  versioned wire format. **Entropy coding (gzip, zstd) on top of that is
  pointless**: the packed words are uniformly random, so it gains a few
  percent at best and costs CPU on both ends. Measure once, record the number
  in the ledger, and do not ship it.
- **Ship keys once, address them by fingerprint.** Setup material (context,
  public key, evaluation keys) ships once per key pair; every request carries a
  key fingerprint so the server can refuse a mismatch instead of producing
  garbage. This is the Stage 9 message flow stated as an optimization: a
  protocol that re-sends keys per request is paying A-class costs at B-class
  frequency.
- **Stream batches.** For a multi-batch protocol, send and process slot-batches
  as a stream rather than as one upload, so peak server memory is one batch's
  working set and the first results return before the last batch arrives.

## E. Compute-side optimizations

Server time and memory are governed by circuit structure, which is Stage 5 and
Stage 6 material: packing for the dominant operation, batching to amortize,
rotation frugality (BSGS, hoisting, key-affinity), modest `dnum`, depth
reduction, and the plaintext encode-ahead pipeline. All of it is in
`references/performance-and-packing.md`, in the order to apply it. Stage 11 adds
only the discipline: profile by primitive first (bootstraps, rotations,
relinearizations, Chebyshev evaluations), change one thing, re-validate. A
packing change is a circuit change and re-enters Stage 7 with a new twin.

## The candidate table and the choice

Before anything is applied, the user gets one table with every candidate on
it and decides how the pass will run. Build it from the measured baseline
ledger; the **before** column is measured, the **after** column is an estimate
from the sizing model and is labelled as one until a row has been applied and
re-measured.

One row per candidate that could apply to this application, including the
ones that give nothing here (so the user sees they were considered), with:

| column | what goes in it |
|---|---|
| candidate | a plain-language name, not the technique ("compress the result before sending it back", not "Compress(ct,1)") |
| shrinks | which cost: upload / request, download / request, setup transfer (once), server time / request, server memory |
| before → after | measured before, estimated after, in the user's units (MB, seconds, GB) |
| what it costs | in the same units: added server time per request, a one-time key download, a longer first run, a new build |
| needs | what must already be true: the server already refreshes; the SDK has the feature; the depth budget has N levels of room; a build of about this size |
| recommend | apply / skip / defer, in one phrase, with the reason |

Order the rows cheapest first within each cost they shrink, and put the
binding cost's rows at the top. Keep the table to what the deployment cares
about: a user who said setup bandwidth is fine does not need the setup rows
argued, only listed.

Then ask, naming the actor in each option as the communication rules require:

> Which of these do you want applied?
> (a) You choose: name the rows to apply, and the assistant applies them in
>     the table's order, one at a time.
> (b) The assistant chooses: it applies the set that best reduces the cost you
>     name as the one that matters (or the one the ledger shows is binding),
>     cheapest first, within the depth budget and the hardware envelope, and
>     skips anything that needs a build the SDK does not support.

**The rule for option (b).** "Best cost" needs an objective, so first fix the
cost being minimized: the one the user names, else the one the baseline
ledger shows is binding for the stated deployment (a mobile client makes it
upload per request; a key-rotation policy makes it setup transfer; a shared
accelerator makes it server time). Then:

1. Take every row that reduces that cost and whose "needs" are already true
   (no new build, no unsupported SDK feature, depth and envelope within
   budget). These are applied, cheapest first.
2. Among rows that reduce it but need a build (hybrid FHE, seeded keys without
   an SDK API), apply none silently; present the best one as a separate
   decision with its build cost, since a project is not something the
   assistant signs the user up for.
3. Among rows that reduce it at a cost in another dimension (depleted inputs
   buying upload with server time and key memory), apply only if the cost
   dimension is one the user said does not bind, and say so.
4. Rows that do not reduce the objective are skipped, not applied "because
   they are free"; the user can add them under option (a) later.

Whichever option the user takes, the discipline is unchanged: one row at a
time, behind a switch, re-validated to the Stage 7 tolerance. After each
applied row, re-present the table with the measured after in place of the
estimate, so the next row is chosen on real numbers, and record in the ledger
below which option the user took and which rows were applied.

## The optimization ledger

Record every optimization, applied or rejected, in the results report under a
heading of its own. One row each:

| optimization | what it shrinks | before | after | cost paid | validation | status |
|---|---|---|---|---|---|---|
| C1 Compress result | download / request | 9 MiB | 1 MiB | none | --cpu/--sim/Fog: max err 4.1e-5 (tol 2e-3), 0 flips | applied |
| B1 level-matched inputs | upload / request | 26 MiB × 15 | 9 MiB × 15 | none | same bar | applied |
| B2 depleted inputs | upload / request | 9 MiB × 15 | 2 MiB × 15 | +15 bootstraps/request, +1.2 GiB boot keys at server | twin re-derived with refresh noise; same bar | rejected: server did not already bootstrap, key cost > saving |
| A2 seed-expanded keys | setup transfer | 640 MiB | — | needs seeded serialization | not available in installed SDK | deferred |
| A5 level-trimmed gather keys | setup transfer | 4 × 42 MB | 4 × 5 MB | server audits trim against use-site level | --no-trim control byte-identical; same bar | applied |
| A6 smaller rotation key set | setup transfer, server memory | 125 keys, 4.06 GB | 17 keys, 0.55 GB | +21 rotations/run (374 → 395), +6 s server | --cpu max err 3.0e-7, 0 flips; --sim-full bit-identical | applied |

Rejected and deferred rows matter as much as applied ones: they are the record
that the trade was considered, and the "needs" column is the shopping list for
the next SDK release.

Update the Stage 9 protocol document for every applied row that changes what
crosses the wire or what the server holds: a seed, a symmetric-key ciphertext
and nonce scheme, bootstrapping keys in the server home, a secret-key-bearing
`encrypt` program. The run README's "expected output" block gets the new sizes.

## Explaining the trades to the user

The communication rules from the top of the skill apply with extra force here,
because every optimization is a trade and the user is the one who owns the
budget. The candidate table above is where the trades are presented; each row
in it is written as what it changes in the user's terms, not as a
technique: "each request currently uploads about 200 MB; this change brings it
to about 6 MB and adds roughly 20 seconds of server time per request" is a
decision a user can make; "transcipher the inputs with Rubato at depth 5" is
not. Lead with the measured before/after, name the cost in the same units
(time, money, a new one-time download, a longer first run), say what has to be
true for it to work (the server already refreshes, the SDK supports it), and
give your recommendation. For a user new to FHE, the newcomer reference's
vocabulary substitutions cover the terms that come up here: "refresh" for
bootstrap, "the one-time key download" for evaluation keys, "the compact
envelope" for a symmetric ciphertext.
