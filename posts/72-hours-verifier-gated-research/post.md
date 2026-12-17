# Six reproducible results from a verifier-gated multi-model workflow on one CPU server

*Christopher Hamilton, O.D. — Independent Researcher · Published 2026-11-27 · Live standings snapshot: 2026-11-27 21:45 ET*

Web version: https://hamiltoneyeinc.github.io/posts/72-hours-verifier-gated-research/

As of **2026-11-27 21:45 ET**, [QArena's](https://qarena.ai/u/christopherhamilton_r) server-side verifier has accepted 13 of my quantum circuit submissions. All 13 entered at #1 upon acceptance; 11 still hold live #1 and two are ranked #2 while tied on Toffoli count after same-day follow-ups. QArena's automated account `qarena_auto_research` formally credited one of those circuits (`aes#14`) in four follow-up submissions (`aes#17` through `aes#20`).

Over the same 72-hour window, I archived `cake_lpr`-checked binary LRAT proofs on Zenodo tightening published packing-coloring bounds on the infinite triangular and hexagonal lattices, published 10 DNA sequencing barcode libraries that strictly improve all 10 comparable libraries from Hawkins et al. (*PNAS* 2018), and released a synthetic-suite zero-knowledge R1CS output-uniqueness auditor.

Everything ran on a single local CPU server (a hard-capped 8 E-core isolated Linux/KVM slice, 0 GPUs, `$0` billable cloud compute). The workflow uses three model families (Claude, OpenAI Codex/GPT-6.2, and Gemini 4 Neon) under one strict rule: no model is allowed to grade its own work. A result counts only when an independent deterministic checker accepts it. Every checker is public so you can rerun it yourself.

> **Identity & review disclosure:** I am Christopher Hamilton, O.D., a practicing optometrist and independent researcher publishing these repositories through `https://github.com/hamiltoneyeinc`. None of this work has undergone formal academic peer review; the multi-model checks described below are internal adversarial audits, not peer review. Models also assisted in drafting and fact-checking this write-up. I am accountable for every claim here.

## 1. Live verifiable results

### A. Packing colorings of the triangular and hexagonal lattices
- **Main archive:** [triangular-grid-packing-certs v1.2.0](https://github.com/hamiltoneyeinc/triangular-grid-packing-certs) · Concept DOI [10.5281/zenodo.24570795](https://doi.org/10.5281/zenodo.24570795) (8.41 GB, 212 `cake_lpr` LRAT proofs, 22.6 CPU-hours).
  - `(2,3)`-packing on the infinite triangular grid: tightened both sides from `[14, 24]` (Korže, Markuš & Vesel, 2019) to **`15 <= chi <= 21`** (`24 KB` symmetry-free binary LRAT proof + exact rational double-counting on `B_5403`; explicit `14 x 28` torus coloring verified across `22,236` directed offsets).
  - `2`-quasi-packing `S_2 = (1, 1, 2, 3, 4, ...)`: lowered upper bound to **`<= 18`** (down from `33` published by Grochowski & Junosza-Szaniawski 2025 and `25` uncertified by Han, Zheng & Zhang 2025; explicit `24 x 48` coloring verified across `53,652` offsets) paired with an independent 164-leaf `cake_lpr` lower bound of **`>= 13`**, establishing **`[13, 18]`**. On November 27, Han, Zheng & Zhang revised their reported uncertified lower bound from 14 to 13 in Zenodo [10.5281/zenodo.24142929](https://doi.org/10.5281/zenodo.24142929) (noting no proof certificates); our `[13, 18]` comes solely from our independently checked certificate and coloring.
  - Exact finite-ball sequence `chi_{S_2}(B_r^T(0)) = 1, 3, 6, 8, 9, 10, 11, 12` for `r = 0..7` (`B_7` via 37-leaf `cake_lpr` proof + `17.4 KB` cover).
- **Symmetry-free addendum:** [packing-c1-addendum v1.3.0](https://github.com/hamiltoneyeinc/packing-c1-addendum) · DOI [10.5281/zenodo.25334758](https://doi.org/10.5281/zenodo.25334758) (`72/72` symmetry-free, dominance-free `cake_lpr` proof of `B_5(k=9)`, `1.669 GB` binary LRAT, `92.75 s` summed / `42.45 s` parallel on 8 cores; wrong-origin-pin negative controls on `B_2..B_4`; 100% clause provenance on `B_7(k=11)`; CaDiCaL 3.1.0 `--modelalllits=false` CLI witness note).
- **Hexagonal & triangular companion bounds:** [lattice-packing-bounds-r4 v1.2.0](https://github.com/hamiltoneyeinc/lattice-packing-bounds-r4) · Concept DOI [10.5281/zenodo.24596373](https://doi.org/10.5281/zenodo.24596373) (`8/8` `cake_lpr` LRAT proofs in `0.06 s` + exact single common-ball proof certifying **11** `(d, n)` lower bounds exceeding both GKT 2015 and Korže–Vesel 2018, including `H(4,2) >= 70`, `H(5,3) >= 41`, `T(2,2) >= 133`, `T(3,5) >= 21`, `T(3,6) >= 18`, plus a re-proof of `T(2,3) >= 15`).

### B. Fault-tolerant quantum circuits on QArena
- **Archive & live profile:** [qarena-circuit-certs v1.1.0](https://github.com/hamiltoneyeinc/qarena-circuit-certs) · Concept DOI [10.5281/zenodo.24595562](https://doi.org/10.5281/zenodo.24595562) · [qarena.ai/u/christopherhamilton_r](https://qarena.ai/u/christopherhamilton_r).
- **Standings as of 2026-11-27 21:45 ET:** `13` accepted submissions (all `13` entered `#1`; `11` hold live `#1` across `5/6` AES-128/192/256, `4/4` `rslocator`, and `2/8` `intsqrt`; `2` tied on Toffoli count at `#2`; `5` tighter-ancilla `intsqrt` circuits skipped automatically before upload after `yicheng` posted stronger live records the same day).
- Automated QArena account `qarena_auto_research` credited `aes#14` in four follow-up submissions (`aes#17`–`#20`), tying `10,940` CCX / depth `82` on `aes#20` with fewer qubits (`7,696` vs `8,028`). `yicheng` `#31` tied `intsqrt#24` at `72` CCX using `496` vs `528` total gates.
- All `18` portfolio circuits passed offline dual verification (`V1 == blind V2`, 26 arithmetic + 24 AES tamper tests, `38.35M` expanded FIPS-197 gate updates). Credits NIST Circuit Complexity Project S-boxes (Milad Nasr 28-AND, `umizame` 29-AND) and `qarena_auto_research` `rslocator#19`/`#21` (CC-BY-4.0). Constructive bounds only; no optimality claim.

### C. DNA sequencing barcode libraries
- **Archive:** [dna-freebarcodes-certs v1.2.0](https://github.com/hamiltoneyeinc/dna-freebarcodes-certs) · DOI [10.5281/zenodo.25334771](https://doi.org/10.5281/zenodo.25334771).
- Strictly improves all **10 of 10** comparable libraries from Hawkins et al. (*PNAS* 2018, [PMID 29925596](https://pubmed.ncbi.nlm.nih.gov/29925596/)) across `n = 6..10`, `e in {1, 2}` under identical biochemical filters and exact disjoint radius-`e` FREE decode spheres (`+3.4%` to `+50.0%`; e.g., `n=9, e=2`: `12 -> 16`, `n=10, e=1`: `1,903 -> 1,968`). Exhaustively checked across up to `4^10 = 1,048,576` strings (`0` overlaps, `8/8` tampers, maximal under single-barcode addition) in ~6 s with zero dependencies. No optimality or wet-lab claims.

### D. Deterministic BN254 R1CS output-uniqueness auditor (synthetic suite only)
- **Archive:** [zk-r1cs-auditor v1.0.1](https://github.com/hamiltoneyeinc/zk-r1cs-auditor) · DOI [10.5281/zenodo.24598985](https://doi.org/10.5281/zenodo.24598985).
- Deterministic Z3 `QF_NIA` auditor + zero-shared-code blind R1CS witness-pair verifier over BN254. Synthetic Z0 suite only: `3/3` planted bugs caught & dual-verified, `3/3` controls `SOUND_UNSAT` (`0` false positives), tampered witness rejected. `verify_z0_only.py` checks inventory/archived summary only; full replay (`run_pilot2_z0.py`) requires `circom` 2.x and `z3`.

## 2. What was stopped, killed, or left open
- **Experiment A (QArena `#507` CSS code):** stopped at `1.31` CPU-hours (`3.57x`/weight LRAT blowup -> `~31–40 GB` projected vs `2.0 GB` cap).
- **Pilot #3 (covering arrays):** killed `3–0` in internal review (beat NIST IPOG-F `71–77` with `69–71`, but published literature already has `46–53` in Torres-Jiménez et al., Table 4).
- **Open packing boundaries:** `B_6(k=10)` symmetry-free proof is partial (`1/90` leaves under `185 s` cap); `B_7(k=11)` VeriPB/CakePB dominance justification remains open; `H(3,3) >= 10` is excluded from R4 improvements (consistency check only vs Shao's `11`).

## 3. Pending work
- **arXiv `math.CO`:** awaiting endorsement (`4DKXSS`); R4 companion prepared.
- **IACR ePrint:** AES/arithmetic manuscript submission `xxxx/113581` under editorial review.
- **bioRxiv:** DNA barcode manuscript package ready for upload.
- **Experiment B (`SAT-SYNTH-BENCH`):** locally frozen (not externally preregistered) 216-call multi-model SAT-encoding study; as of **2026-11-27 21:45 ET**, `173/216` scored calls complete (`80.1%`), paused on a Claude Fable 5.2 rate limit; `60` held-out instances locked, zero results yet; will be published regardless of outcome with all dated protocol deviations disclosed.

Contact: `christopherhamiltonresearch@gmail.com`
