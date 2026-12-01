# The-Geometry-of-Commitment-Value-in-Network-Congestion-Games

**WSCAR · Reproducibility companion**

*Bayesian Wardrop equilibria · Strategic communication · Information design*

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Reproducibility](https://img.shields.io/badge/Reproducibility-Frozen%20artifacts-087F8C?style=for-the-badge)](#reproducibility)
[![Numerical campaign](https://img.shields.io/badge/Numerical%20campaign-144%2F144-26734D?style=for-the-badge)](#reference-results)

[![NumPy](https://img.shields.io/badge/NumPy-Numerics-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-Optimization-0054A6?logo=scipy&logoColor=white)](https://scipy.org/)
[![SymPy](https://img.shields.io/badge/SymPy-Symbolic%20algebra-3B5526?logo=sympy&logoColor=white)](https://www.sympy.org/)
[![pandas](https://img.shields.io/badge/pandas-Data%20analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Vector%20figures-11557C)](https://matplotlib.org/)
[![Integrity](https://img.shields.io/badge/Integrity-SHA--256-475569)](#integrity-and-provenance)

**Frédy Pokou** · [ORCID](https://orcid.org/0000-0003-3913-3073)

[Overview](#overview) · [Research contributions](#research-contributions) · [Reference results](#reference-results) · [Quick start](#quick-start) · [Full reproduction](#full-reproduction) · [Citation](#citation)

</div>

---

## Overview

This repository accompanies the manuscript *The Geometry of Commitment Value in Network Congestion Games*. It contains the frozen computational campaign, the original solver, benchmark inputs, symbolic checks and figure-generation code used to study public communication in binary-state affine nonatomic congestion games.

An informed coordinator minimizes realized total travel cost but may lack incentives to implement the information policy that would be optimal under commitment. The paper investigates how the affine geometry of the Bayesian Wardrop response restricts the economic gains attainable with and without commitment.

The artifact separates three layers of evidence: analytical examples, symbolic calculations and numerical network experiments. The benchmark experiments are designed to illustrate the theory rather than to estimate causal effects or calibrate congestion costs from observed traffic.

## Research contributions

For a prior $p$, let $C^{NI}$ denote the no-information cost, $C^{FR}$ the full-revelation cost, $C^S$ the minimum cost over strategic communication equilibria, and $C^C$ the minimum cost under commitment to a public information policy. The two gains are

$$
G_S(p)=C^{NI}(p)-C^S(p),\qquad
G_C(p)=C^S(p)-C^C(p).
$$

The manuscript develops the following structural results:

| Result | Main implication |
|:--|:--|
| **Spectral geometry** | On a fixed feasible-flow face, the excited distinct generalized eigenspaces determine the exact affine dimension of the Wardrop trajectory and a spectral representation of expected cost curvature. |
| **One-dimensional barrier** | Under the fixed-face hypothesis, affine dimension at most one implies $G_S(p)G_C(p)=0$. Endpoint incentive margins and quadratic cost coefficients distinguish the economic regimes in the nonconstant scalar case. |
| **Sharpness** | Three-route games with two effective dimensions exhibit robust coexistence of both gains, including when full revelation is not incentive compatible. |
| **Face transitions** | An explicit two-route game shows that coexistence can occur in affine dimension one when the feasible-flow face changes. |
| **Structured computation** | Localized perturbations and invariant offsets yield restrictions exploited by the numerical procedure. |

The strategic benchmark is a best-equilibrium value, not a prediction of which equilibrium is selected. The committed benchmark is restricted to public signals.

## Reference results

<div align="center">

| Network games | Game–prior pairs | Computational runs | Economic rows |
|:--:|:--:|:--:|:--:|
| **36** | **180** | **144** | **720** |

</div>

### Analytical witnesses

| Witness | Routes | Fixed face | Affine dimension | Prior | $G_S$ | $G_C$ |
|:--|--:|:--:|--:|--:|--:|--:|
| A · Credible revelation | 3 | Yes | 2 | 0.35 | 0.031458 | 0.003012 |
| B · Interior communication | 3 | Yes | 2 | 0.50 | 0.002393 | 0.004205 |
| C · Face transition | 2 | No | 1 | 0.20 | 0.300000 | 0.109110 |

Values are rounded. Witness C was developed during the subsequent mathematical audit and is not part of the frozen network campaign. Its independent symbolic check is included.

### Network benchmarks

| Network | Nodes | Directed arcs | OD pairs | Games |
|:--|--:|--:|--:|--:|
| Sioux Falls | 24 | 76 | 528 | 12 |
| Eastern Massachusetts (EMA) | 74 | 258 | 1,113 | 12 |
| Anaheim | 416 | 914 | 1,406 | 12 |
| **Total games** | | | | **36** |

The experiment uses fixed origin–destination demands, common free-flow offsets and hypothetical increases in affine congestion slopes. Two disjoint arc families per network are selected in a locked SHA-256 order, excluding development arcs. Nested perturbations affect 1, 2 or 4 arcs at capacity reductions of 15% or 35%. Five priors are evaluated per game.

### Economic and spectral diagnostics

| Diagnostic | Archived result |
|:--|--:|
| Positive strategic gain, agreement across methods and repetitions | 10 / 180 |
| Positive commitment value, agreement across methods and repetitions | 11 / 180 |
| Joint positivity detected by both methods | 0 / 180 |
| Positive commitment value meeting the 25% relative-width criterion | 0 / 180 |
| Maximum common lower commitment diagnostic | 17.47 ppm of no-information cost |
| Games with 0 / 1 / 2 / 3 detectable spectral directions | 24 / 6 / 5 / 1 |
| Games exceeding the conditional fixed-face rank bound | 2 / 36 |

The last two games are the single-arc Sioux Falls family B cases. Their median second singular-value-to-error ratios are approximately **9.18** and **80.52**, for the 15% and 35% capacity reductions, respectively.

### Paired computational comparison

| Metric | Uniform repair | Adaptive repair | Change |
|:--|--:|--:|--:|
| Economic targets attained (of 180) | 149 | 168 | +19 |
| Positive commitment diagnostics | 11 | 14 | +3 |
| Retained cells | 800 | 568 | −29.0% |
| Oracle calls | 10,192 | 7,398 | −27.4% |
| Repair linear programs | 704 | 290 | −58.8% |
| Construction time (s) | 99.57 | 97.39 | −2.2% |
| Recorded time including probes (s) | 128.99 | 125.29 | −2.9% |
| Nonconverged point solves | 4 / 1,356 | 82 / 1,062 | +78 |
| Failed oracle probes | 0 / 3,756 | 0 / 2,766 | 0 |

Computational work is summed over 72 runs per method. Both methods have the same maximum cell budget, not the same CPU budget. The comparison is an internal ablation; it does not establish superiority over published algorithms or a systematic runtime advantage.

> [!IMPORTANT]
> A zero lower diagnostic does not establish a zero economic gain. The reported intervals are numerical error envelopes, not statistical confidence intervals. The spectral diagnostic does not identify exact feasible-flow faces. All nonconvergences and unresolved outcomes remain in the archive.

---

## Reproducibility

Three workflows are available, depending on whether the objective is to inspect the paper's results, check the analytical identities or rerun the full numerical experiment.

```mermaid
flowchart TD
    A[Locked solver and TNTP inputs] --> B[Full numerical campaign]
    B --> C[New timestamped results]
    D[Frozen Windows results] --> E[Archived CSVs and manifests]
    E --> F[Read-only result checks]
    E --> G[Vector figure regeneration]
    H[Exact rational witness primitives] --> I[Independent SymPy checks]
```

The frozen reference run and its code remain unchanged. Figure regeneration does not invoke a network solver. New numerical runs write to unique output directories.

### Artifact layout

The commands below assume that the **contents** of the outer reproducibility archive have been extracted into the repository root, preserving the original paths.

```text
.
├── README.md
├── ORL_WSCAR_FINAL_NUMERICAL_V1.zip
├── WSCAR_FINAL_NUMERICAL_20261130T185023Z_6e5c7372.zip
├── ARCHIVE_SHA256.json
├── INPUT_SHA256.json
├── inputs/
│   └── P0_20261130T100706Z_0bf83070/
│       └── RAW/benchmarks/
│           ├── SiouxFalls/
│           ├── EMA/
│           └── Anaheim/
└── checks/
    ├── ORL_P0_exact_audit.py
    ├── ORL_P0_exact_audit_results.txt
    ├── NEW_CASES.json
    ├── review_checks.py
    ├── REVISION_CHECKS.txt
    └── build_figures.py
```

| Artifact | Purpose |
|:--|:--|
| [Solver archive](ORL_WSCAR_FINAL_NUMERICAL_V1.zip) | Original WSCAR implementation, locked cases and protocol, unit tests and solver documentation. |
| [Reference results](WSCAR_FINAL_NUMERICAL_20261130T185023Z_6e5c7372.zip) | Complete Windows run, raw results, figure data, tables, reports and manifests. |
| [Symbolic audit](checks/ORL_P0_exact_audit.py) | Independent exact-arithmetic checks for all three analytical witnesses. |
| [Result audit](checks/review_checks.py) | Endpoint cost identities, economic aggregation and spectral replay. |
| [Figure generator](checks/build_figures.py) | Regenerates four vector PDF figures from frozen CSV files. |
| [Archive manifest](ARCHIVE_SHA256.json) and [input manifest](INPUT_SHA256.json) | SHA-256 fingerprints of the original archives and the six TNTP inputs. |

## Quick start

### 1. Create the environment

Python 3.12 is the reference interpreter. Using Conda or Miniforge:

```bash
conda create -n orl-wscar -c conda-forge python=3.12 numpy scipy sympy=1.14 pandas matplotlib jinja2 -y
conda activate orl-wscar
```

The archived Windows report records Python **3.12.16**, NumPy **2.5.4**, SciPy **1.18.1** and SymPy **1.14.0** (the latter in the symbolic subrun). A complete platform-specific environment lock is not supplied. The command above creates a compatible environment rather than promising byte-identical numerical outputs on another platform. Record installed versions when reporting a reproduction.

### 2. Verify and extract the original archives

Run from the repository root. The following commands work in Windows Anaconda Prompt and ordinary POSIX shells:

```bash
python -c "import hashlib,json; from pathlib import Path; m={**json.loads(Path('ARCHIVE_SHA256.json').read_text()),**json.loads(Path('INPUT_SHA256.json').read_text())}; bad=[p for p,h in m.items() if not Path(p).is_file() or hashlib.sha256(Path(p).read_bytes()).hexdigest()!=h]; print('SHA-256:', 'PASS' if not bad else bad); raise SystemExit(bool(bad))"
python -m zipfile -e ORL_WSCAR_FINAL_NUMERICAL_V1.zip reproduction/solver
python -m zipfile -e WSCAR_FINAL_NUMERICAL_20261130T185023Z_6e5c7372.zip reproduction/reference
```

Use a new `reproduction/` directory to keep the archived inputs and original ZIPs intact. Do not continue if a checksum fails.

### 3. Replay the symbolic and numerical checks

The original audit scripts expect their CSV inputs alongside the scripts. Stage copies in a separate working directory:

```bash
python -c "from pathlib import Path; import shutil; r=Path('reproduction/reference/WSCAR_FINAL_NUMERICAL_20261130T185023Z_6e5c7372'); w=Path('reproduction/checks'); shutil.copytree('checks',w,dirs_exist_ok=True); [shutil.copytree(r/n,w/n,dirs_exist_ok=True) for n in ('FIGURE_DATA','TABLE_DATA')]"
python reproduction/checks/ORL_P0_exact_audit.py
python reproduction/checks/review_checks.py
```

Expected reference checks include:

```text
WITNESS1 PASS
WITNESS2 PASS
WITNESS3 PASS
SCALAR_ENDPOINT_CLASSIFICATION: exact wedge and curvature identities PASS
ECONOMIC_COUNTS: 180 pairs, 10 common GS, 11 common GC, 0 joint, 0 gain-width target
SPECTRAL: 144 classifications reproduced, 36 distinct games, 2 above conditional bound
```

The actual output includes additional expressions and numerical details. See [symbolic reference output](checks/ORL_P0_exact_audit_results.txt) and [revision checks](checks/REVISION_CHECKS.txt). These checks verify specific algebraic identities and archived results, not the entire mathematical proof in a proof assistant.

### 4. Rebuild the publication figures

```bash
python reproduction/checks/build_figures.py
```

The generated files are written to `reproduction/figures/`:

| File | Content |
|:--|:--|
| `FORL1.pdf` | Analytical strategic and commitment gain regimes |
| `FORL2.pdf` | Network commitment diagnostics and numerical uncertainty |
| `FORL3.pdf` | Paired economic targets and computational effort |
| `FORL4.pdf` | Localized perturbations and normalized singular spectra |

No network experiments are rerun in this workflow. The original source CSVs remain intact. The manuscript's separate TikZ illustration is part of the manuscript LaTeX project, not this computational archive.

<details>
<summary><strong>Optional: display a figure preview on GitHub</strong></summary>

After extracting the frozen results, the PNG/SVG files under `reproduction/reference/WSCAR_FINAL_NUMERICAL_20261130T185023Z_6e5c7372/FIGURES/` can be used as repository previews. For a public repository, copy a selected image to an `assets/` directory and reference it with a relative Markdown image path. The frozen PNGs are the original numerical exports; the four regenerated PDFs are the revised manuscript plots.

</details>

## Full reproduction

### 1. Run the tests

From the repository root:

```bash
cd reproduction/solver
python -m unittest -v test_final.py test_prefinal.py
cd network_engine
python -m unittest -v test_continuation.py test_economic.py
cd ../theory_engine
python -m unittest -v test_values21.py
cd ..
```

The release includes logs for 45 unit tests (10 integration, 20 network-engine and 15 symbolic-engine tests). The numerical release also runs 40 small-instance value regressions without fallback and three analytical rank controls. The 40 regressions are case–prior combinations, not 40 independent network experiments.

### 2. Fix numerical thread counts

Run from `reproduction/solver`.

**Windows Anaconda Prompt**

```bat
set MKL_NUM_THREADS=1
set OPENBLAS_NUM_THREADS=1
set OMP_NUM_THREADS=1
```

**Linux / macOS (Bash or Zsh)**

```bash
export MKL_NUM_THREADS=1
export OPENBLAS_NUM_THREADS=1
export OMP_NUM_THREADS=1
```

### 3. Execute the locked experiment

```bash
python -c "from pathlib import Path; import subprocess,sys; subprocess.check_call([sys.executable,'-u','run_final.py','--root',str(Path('../runs').resolve()),'--source-run',str(Path('../../inputs/P0_20261130T100706Z_0bf83070').resolve())])"
```

The wrapper converts both paths to absolute paths before launching the original runner. This matters because the symbolic regression is executed in a separate working directory. To perform an installation smoke test, add `'--smoke'` to the end of the argument list. This runs a historical development case only and is not part of the final panel.

The full run creates `reproduction/runs/WSCAR_FINAL_NUMERICAL_<UTC>_<ID>/`. The reference completion criteria are 144 completed runs, 720 economic rows, zero recorded exceptions or invalid runs, zero failed oracle probes and 40 resolved symbolic case–prior regressions. Use `REPORT.json` and `FINAL_AUDIT.json` to check completion. A completed campaign need not meet every numerical tolerance or produce favorable gains.

<details>
<summary><strong>Locked experimental parameters</strong></summary>

| Parameter | Value |
|:--|:--|
| Networks | Sioux Falls, EMA, Anaheim |
| Arc families per network | 2 |
| Number of perturbed arcs | 1, 2, 4 |
| Capacity reductions | 15%, 35% |
| Prior grid | 0.10, 0.35, 0.50, 0.80, 0.90 |
| Relative Wardrop point-gap target | 1e-9 |
| Economic width target | 1e-5 × max(1, absolute estimated NI cost) |
| Initial / maximum cells | 4 / 32 |
| Column-generation iteration limit | 100 |
| Methods | `ADAPTIVE_REPAIR`, `UNIFORM_REPAIR` |
| Repetitions | 2, reversed method order |
| Numerical threads | 1 per configured thread pool |
| Relative commitment-gain width criterion | 25% of a strictly positive lower diagnostic |

The authoritative settings are `FINAL_PROTOCOL.json` and `FINAL_CASES_LOCK.json` inside the solver archive. The economic stopping criterion concerns the widths of the strategic and committed **costs**, not the relative width of a small gain.

</details>

### Result files and interpretation

| Output | Content |
|:--|:--|
| `REPORT.json`, `FINAL_AUDIT.json` | Completion, code versions, checks and scope flags |
| `CASES.json`, `PROTOCOL.json` | Executed design and parameter registry |
| `economic_values.csv` | All 720 economic records, including intervals and unresolved cases |
| `fairbench.csv`, `nodes.csv`, `probes.csv`, `trace.csv` | Computational effort, point-solve status and sampled diagnostics |
| `spectral.csv`, `SPECTRAL_SAMPLES.json`, `MODELS.json` | Spectra, flows and piecewise response models |
| `FIGURE_DATA/`, `TABLE_DATA/` | Plot-ready and tabular data |
| `FIGURES/`, `TABLES/` | Original PNG/SVG figures and LaTeX tables |
| `RANK_CONTROLS.json`, `THEORY_LOG.txt` | Analytical controls and symbolic regression log |
| `ASSERTION_REGISTRY.csv`, `SHA256SUMS.txt` | Claim scope and file fingerprints |

The reference report deliberately retains `publication_ready=false`, `final_ready=false`, `external_baseline_ready=false`, `face_identification_ready=false` and `empirical_structural_ready=false`. These are scope markers rather than missing output files. The numerical completion flag is `numerical_campaign_completed=true`.

## Integrity and provenance

The original archive fingerprints are recorded in [ARCHIVE_SHA256.json](ARCHIVE_SHA256.json). Input hashes are recorded in [INPUT_SHA256.json](INPUT_SHA256.json), and the numerical runner checks the actual TNTP inputs against the locked case registry.

The extracted solver contains `PACKAGE_SHA256.txt`; the reference results contain `SHA256SUMS.txt` and 20 Python-file hashes in `REPORT.json`. The reference archive has 51 entries in its result manifest. These controls distinguish the frozen artifacts from later reruns. Numerical roundoff and runtime may vary across environments, so exact file-hash equality is not a suitable criterion for cross-platform reruns.

## Scope and limitations

- The fixed-face theorem is conditional. The network experiments do not reconstruct all faces of the multicommodity feasible-flow polytope.
- The 36 games are designed scenarios on three reused benchmark networks. Nested arc families, priors and repeated executions are not independent statistical observations.
- TNTP experiments use invariant offsets and hypothetical slope perturbations. They are not an empirical structural calibration. Historical PeMS summaries are contextual only.
- The numerical envelopes use ordinary floating-point arithmetic; sampled second-oracle checks do not constitute an independent full assignment solver or a formal proof of exact strategic equilibria.
- Joint positivity is established analytically, but it was not detected in the final network panel. No positive commitment diagnostic meets the prespecified 25% relative-width criterion.
- The adaptive method reduces several aggregate operation counts but exhibits more nonconverged point solves. No external algorithm comparison or systematic speedup is established.

## Data attribution and reuse

The TNTP inputs originate from [Transportation Networks for Research](https://github.com/bstabler/TransportationNetworks). The archived network and trip files are preserved without modification.

This artifact was prepared as a private research handoff. No software license, public release DOI or independently awarded artifact badge is included. Before public redistribution, the repository maintainer should confirm the applicable terms for the six TNTP files and supply an explicit software license where authorized. The badges above describe the archived artifact and its recorded status; they do not represent third-party certification.


