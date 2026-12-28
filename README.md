# MTEval: Benchmark and Evaluation Framework for Metamorphic Testing Adequacy Criteria

[![Release](https://img.shields.io/github/v/release/mteval-bench/mteval)](https://github.com/mteval-bench/mteval/releases/latest)
[![Dataset DOI](https://img.shields.io/badge/Dataset_DOI-10.5281%2Fzenodo.24424157-blue.svg)](https://doi.org/10.5281/zenodo.24424157)
[![Tests](https://github.com/mteval-bench/mteval/actions/workflows/tests.yml/badge.svg)](https://github.com/mteval-bench/mteval/actions/workflows/tests.yml)
[![Python](https://img.shields.io/badge/Python-3.10%20%7C%203.11%20%7C%203.12-blue.svg)](https://python.org)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-yellowgreen.svg)](LICENSE)

> **Official repository and research artifact** for the paper
> *"MTEval: A Benchmark and Empirical Evaluation of Test Adequacy Criteria for Metamorphic Testing"* (manuscript in preparation), by Nguyen Huu-Phuong, Nguyen Khanh-Chi, Duong Minh-Duc,
> Vu Thi-Hanh-Trang, Nguyen Dinh-Quang-Anh, Nguyen Duc-Huy, Nguyen Nho-Quoc-Viet and Huynh Quyet-Thang
> (School of Information and Communications Technology, Hanoi University of Science and Technology).
> The dataset is on Zenodo: [10.5281/zenodo.24424157](https://doi.org/10.5281/zenodo.24424157) (v1.0, CC-BY-4.0).
> The code that goes with it is in this repository's [releases](https://github.com/mteval-bench/mteval/releases).

---

## Overview

Metamorphic testing (MT) tests programs without a test oracle by checking a *metamorphic relation* (MR) between the
outputs of a source input and a follow-up input. Many adequacy criteria have been proposed for MT test suites, but they
were evaluated separately, mostly on small programs, without controlling suite size and without shared data.

MTEval provides:

- **A benchmark** of 11 C/C++ subjects in three scale tiers (SQLite, DuckDB and Z3; grep; seven SIR programs):
  metamorphic test pairs labelled with their MR, per-side coverage of each pair, and measured pair × mutant kill matrices.
- **74 registered adequacy metrics** (`mteval metrics`). Each one declares the paper it comes from and how it was
  checked, or that it is new to this project; see [docs/REGISTRY.md](docs/REGISTRY.md).
- **Meta-metrics and statistics** to score metrics against fault detection: Kendall/Spearman and size-controlled
  correlations, decision metrics, random-effects pooling across subjects, paired bootstrap and Holm correction.
- **A dataset audit** (`mteval dataset audit`) that reports hard errors and measured warnings instead of a pass/fail rating.

---

## Repository layout

| Path | Contents |
|:---|:---|
| `mteval/` | Python package: metrics, meta-metrics, inference, dataset audit and loader, runner, CLI |
| `experiments/` | Evaluation scripts; results go to `experiments/outputs/` |
| `tests/` | Test suite (`pytest`) |
| `docs/` | Protocol, metric registry, dataset spec, quality gate, reproducibility, dataset release notes |
| `tools/` | Maintainer scripts (publish, repro, docs generation) |
| `factory/release_v1/` | Build-server scripts that produced the v1 dataset packages (see its README); prebuilt toolchain image of the small and medium tier: `ghcr.io/mteval-bench/mteval-dataset-builder:v1.0` |

---

## Benchmark (dataset v1.0)

Zenodo record [`10.5281/zenodo.24424157`](https://doi.org/10.5281/zenodo.24424157), version `v1.0`, published
9 December 2026 under CC-BY-4.0: 11 subjects, 52,092 pairs (49,604 valid), 44,403 mutants. The MD5 and SHA-256 of every
package are in [`mteval/data/catalog.json`](mteval/data/catalog.json); the numbers below were counted from the packages.

| Subject | Tier | Domain | MRs | Test pairs (valid) | Mutants | Killed | Reached by a pair | Package |
|:---|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---|
| **SQLite** | Large | DBMS | 6 | 6,000 (6,000) | 19,328 (all but 33) | 732 | 32% | `mteval_sqlite_v1.tar.gz` (761.3 MB) |
| **DuckDB** | Large | DBMS | 6 | 6,000 (5,990) | 14,328 (all but 35) | 613 | 28% | `mteval_duckdb_v1.tar.gz` (753.7 MB) |
| **Z3** | Large | SMT solver | 3 | 3,000 (2,138) | 6,628 (all) | 96 | 20% | `mteval_z3_v1.tar.gz` (595.5 MB) |
| **grep** | Medium | Text processing | 6 | 3,000 (3,000) | 2,986 (all) | 368 | 53% | `mteval_grep_v1.tar.gz` (23.0 MB) |
| **replace** | Small (SIR) | Text processing | 3 | 3,007 (2,997) | 303 | 121 | 96% | `mteval_replace_v1.tar.gz` (3.8 MB) |
| **print_tokens** | Small (SIR) | Text processing | 3 | 6,673 (6,384) | 158 | 72 | 94% | `mteval_printtokens_v1.tar.gz` (5.2 MB) |
| **print_tokens2** | Small (SIR) | Text processing | 3 | 6,651 (6,067) | 157 | 64 | 96% | `mteval_printtokens2_v1.tar.gz` (6.0 MB) |
| **schedule** | Small (SIR) | Scheduling | 3 | 6,033 (5,551) | 83 | 49 | 100% | `mteval_schedule_v1.tar.gz` (4.9 MB) |
| **schedule2** | Small (SIR) | Scheduling | 3 | 6,176 (5,936) | 124 | 42 | 100% | `mteval_schedule2_v1.tar.gz` (5.4 MB) |
| **tot_info** | Small (SIR) | Numerical | 3 | 1,463 (1,459) | 221 | 89 | 96% | `mteval_totinfo_v1.tar.gz` (1.4 MB) |
| **tcas** | Small (SIR) | Control logic | 3 | 4,089 (4,082) | 87 | 49 | 92% | `mteval_tcas_v1.tar.gz` (0.8 MB) |

> *Killed: mutants killed by at least one valid pair, as in the paper: crash and timeout cells and, for Z3, SAE pairs do not count (2,295 in total). With them, the packages hold 960 killed mutants for SQLite, 940 for DuckDB and 125 for Z3; the other subjects do not change. CVC4 was withdrawn on 6 December 2026 (its 125 mutants are all in the command-line driver and none is killed on a valid pair); TVM, PostgreSQL and PocketFFT are not in the deposit. Run `mteval dataset audit` on a package before relying on its kill matrix (the DBMS subjects need `kill_matrix_strict`; the paper's ground truth is `MS_mt_rel_strict`).* For the per-check semantics see [docs/QUALITY_GATE.md](docs/QUALITY_GATE.md).

The record also carries `defect4mr_scientific.tar.gz`, a package in MTEval format built from Defect4MR (see below).
Release notes of the packages: [docs/release_v1/CHANGELOG.md](docs/release_v1/CHANGELOG.md); datasheet:
[docs/release_v1/DATASHEET.md](docs/release_v1/DATASHEET.md).

---

## Real defects: Defect4MR

[Defect4MR](https://doi.org/10.5281/zenodo.21203424) by Meng Li, Xiaohua Yang, Jie Liu and Shiyu Yan is a separate
benchmark of real defects in scientific-computing libraries; it is not part of the MTEval dataset. MTEval ships its
records in [`mteval/data/REAL_DEFECTS_49_MASTER.json`](mteval/data/REAL_DEFECTS_49_MASTER.json): 49 defects
(34 `verified_full`, 15 `candidate_full`) from 22 projects. The five pattern classes below are MTEval annotations,
not Defect4MR data.

| Pattern | Defects | `verified_full` | Projects |
|:---|:---:|:---:|:---|
| `m_conv` (convergence, limits and rates) | 26 | 14 | Castro, FFTW, SUNDIALS, MAGMA, PocketFFT, LAPACK, CuPy, DeepXDE, Eigen, PETSc, SciPy (stats), Trilinos |
| `m_mono` (monotonicity and order) | 9 | 8 | FFTW, SUNDIALS, PocketFFT, LAPACK, DataInterpolations.jl, CHOLMOD, Boost.Math, SciPy (stats) |
| `m_rev` (reversibility and round trip) | 8 | 6 | FFTW, LAMMPS, SUNDIALS, NumPy (fft), OrdinaryDiffEq.jl, FrEIA |
| `m_inv` (invariance and symmetry) | 4 | 4 | GraphBLAS, BLIS, SciPy (sparse) |
| `m_adj` (adjointness and duality) | 2 | 2 | OpenBLAS, LAPACK |
| **Total** | **49** | **34** | 22 projects |

`python experiments/run_defect4mr_evaluation.py --download` fetches Defect4MR v1.0.1, checks its checksum and runs the
kill-matrix metrics against its real-defect detection table
([experiments/outputs/defect4mr_evaluation.md](experiments/outputs/defect4mr_evaluation.md)).
`--tarball defect4mr_scientific.tar.gz` evaluates the MTEval-format package instead. Coverage-based metrics cannot be
evaluated on either: neither has per-test coverage. Details: [docs/DEFECT4MR_BENCHMARK.md](docs/DEFECT4MR_BENCHMARK.md).

---

## Getting started

Python 3.10, 3.11 or 3.12 on Linux or macOS. CI runs on Ubuntu.

To use the package and the command line, install it from GitHub:

```bash
pip install "git+https://github.com/mteval-bench/mteval.git@v1.1.1"
```

MTEval is not on PyPI: `pip install mteval` installs an unrelated machine-translation tool.

To run the experiments or work on the code, install from source:

```bash
git clone https://github.com/mteval-bench/mteval.git
cd mteval
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"

pytest -q                                    # tests
ruff check mteval tests tools experiments    # lint
mypy                                         # type check
```

---

## Command line

```bash
mteval metrics                    # list the registered adequacy metrics
mteval dataset list               # subjects in the catalog and their cache status
mteval dataset download tcas      # download one package from Zenodo into ~/.cache/mteval/subjects/
mteval dataset download --tier small   # or a whole tier (large, medium, small)
mteval dataset verify tcas        # check the cached package against its MANIFEST.sha256
mteval dataset validate ~/.cache/mteval/subjects/tcas   # package layout
mteval dataset audit ~/.cache/mteval/subjects/tcas      # errors and measured warnings

# Score one metric on a random suite of k pairs (the subject must be downloaded first)
mteval evaluate --subject tcas --metric MC_line --suite-size 50 --seed 0
```


---

## Python API

```python
import numpy as np
import mteval

subject = mteval.load_subject("tcas")          # downloads the package if it is not cached
print(subject)                                  # <Subject: tcas (MRs: 3, Mutants: 87, Telemetry: [...])>

suite = np.array([0, 1, 5, 12, 18, 24, 42])     # pair indices
print(subject.evaluate_metric("MC_line", suite))
scores = subject.evaluate_all_metrics(suite, metric_names=["C_branch", "MC_line", "BCMD"])
```

Without `metric_names`, `evaluate_all_metrics` runs every registered metric.

```python
from mteval.dataset.quality import audit_dataset

report = audit_dataset("/path/to/subject", live_exec_test=False)
for f in report.errors:      # hard defects: do not use the dataset
    print("ERROR", f.check_id, f.message)
for f in report.warnings:    # measured biases: read before trusting the kill matrix
    print("WARN ", f.check_id, f.message)
```

---

## Selected adequacy metrics

These are the metrics the paper evaluates: branch coverage as the baseline, and five published measures, one per original
paper. A test suite $T$ is a set of test pairs $t = (t_a, t_b)$, where $t_a$ is the source input and $t_b$ the follow-up input.

| Group | Measure | Name in MTEval | Score of $T$ | Source |
|:---|:---|:---|:---|:---|
| Traditional coverage | Branch coverage (baseline) | `C_branch` | $\frac{1}{\vert E\vert}\left\vert\bigcup_{t\in T}\left(Cov(t_a)\cup Cov(t_b)\right)\right\vert$, branches | [Asrafi et al. 2011](https://doi.org/10.1109/SSIRI.2011.21) |
| Differential coverage | Metamorphic Coverage (MC) | `MC_line` | $\frac{1}{\vert E\vert}\left\vert\bigcup_{t\in T}\left(Cov(t_a)\triangle Cov(t_b)\right)\right\vert$, lines | [Ba et al. 2026](https://doi.org/10.1145/3832104) |
| Differential coverage | Branch coverage Manhattan distance (BCMD) | `BCMD` | $\frac{1}{\vert T\vert}\sum_{t\in T}\left\vert Cov(t_a)\triangle Cov(t_b)\right\vert$, branches | [Cao et al. 2013](https://doi.org/10.1109/QSIC.2013.43) |
| MR-aware | k-MR, with $q = 3$ | `A_kMR3_branch` | $\frac{1}{\vert E\vert}\sum_{e\in E}\max_{t\in T: e\in Cov(t_a)}\min\left(\frac{n_T(t_a)}{q}, 1\right)$, branches | [Fu et al. 2024](https://doi.org/10.48550/arXiv.2412.20692) |
| Input diversity | Textual diversity (TD) | `TD_tfidf` + `TD_lexical` | $\frac{1}{\vert T\vert}\sum_{t\in T}\left[1-\cos\left(v(t_a),v(t_b)\right)+\frac{\vert W(t_a)\cup W(t_b)\vert}{w(t_a)+w(t_b)}\right]$ | [Giramata et al. 2025](https://doi.org/10.1109/AITest66680.2025.00031) |
| Input diversity | Test Set Diameter (TSDm) | `TSDm` | $\max_{0\le i\le\vert T\vert-2}\frac{Z(Y_i)-\min_{y\in Y_i}Z(y)}{\max_{y\in Y_i}Z(Y_i\setminus\lbrace y\rbrace)}$ | [Feldt et al. 2016](https://doi.org/10.1109/ICST.2016.33) |

- $Cov(t)$: the code elements (lines or branches) that input $t$ executes; $E$: all code elements; $\triangle$: symmetric difference.
- $n_T(t_a)$: the number of MRs in $T$ that use the source input $t_a$. The original paper names the threshold $k$ instead of $q$.
- $v$: TF-IDF vector; $W$: set of distinct words; $w$: number of words. TD uses two of the six original components; the others need language models.
- $Z$: compressed size; $Y_0$: the inputs of all pairs in $T$; $Y_{i+1}$: $Y_i$ without the element whose removal leaves the largest compressed size.

The paper also reports variants as robustness checks: line coverage (`C_line`), MC on branches and functions (`MC_branch`, `MC_func`),
hit-count differences (`mc_hit`), the other distances of Cao et al. (`SCMD`, `SFHD`, `BFHD`), k-MR with $q = 1$ (`A_kMR1_branch`)
and edit distance (`TD_levenshtein`).

The registry has 74 metrics in total, including project-defined ones that the paper does not evaluate.
[docs/REGISTRY.md](docs/REGISTRY.md) (generated from the code) lists them all, with the source and fidelity of each.

---

## Dataset quality audit

`mteval dataset audit <subject>` produces a report instead of a rating:

- **Errors** (the dataset must not be used): missing files, SHA-256 mismatch, non-contiguous pair ids, missing input files, kill/crash indices outside the pair range, kills on a mutant no pair reached, kills on pairs that already fail on the unmutated program, inconsistent counts, coverage indices outside the declared universe.
- **Warnings** (measured, with numbers): crash-contaminated kills, mostly unreachable mutants, crash-dominated mutants, thin ground truth, common-path blindness, small coverage universe, MR imbalance, missing provenance.
- **Metrics**: every number behind a finding (kill rate, kill rate among reached mutants, strict kill count, ...).

The audit cannot prove that kills were really measured: self-consistent fabricated data passes the structural checks, so provenance is reported, not certified. See [docs/QUALITY_GATE.md](docs/QUALITY_GATE.md).

---

## Documentation

- [docs/PACKAGE_SCHEMA_v1.md](docs/PACKAGE_SCHEMA_v1.md): layout and schema of the published packages ([docs/DATASET_SPEC.md](docs/DATASET_SPEC.md) is an earlier design, kept for reference).
- [docs/QUALITY_GATE.md](docs/QUALITY_GATE.md): what the dataset audit checks.
- [docs/REGISTRY.md](docs/REGISTRY.md): all metrics with their sources; [docs/METRICS.md](docs/METRICS.md): formulas of the project-defined metrics and of the mutation scores.
- [docs/PROTOCOL.md](docs/PROTOCOL.md): evaluation protocol.
- [docs/REPRODUCIBILITY.md](docs/REPRODUCIBILITY.md): how to rebuild and re-check the results.
- [INSTALL.md](INSTALL.md): requirements, library versions and install steps.
- [REPRODUCE.md](REPRODUCE.md): a small example, recomputing the tables from stored results, and a full rerun.
- [docs/DEFECT4MR_BENCHMARK.md](docs/DEFECT4MR_BENCHMARK.md): the Defect4MR records.
- [docs/LARGE_BENCHMARK.md](docs/LARGE_BENCHMARK.md): profiles of the three large subjects (SQLite, DuckDB, Z3) in v1.0.

---

## Citation

Please cite the paper and the dataset. The paper is not published yet; this entry will get its venue or arXiv
identifier when it is. [CITATION.cff](CITATION.cff) has the same information (GitHub's "Cite this repository").

```bibtex
@unpublished{mteval2026paper,
  author = {{Nguyen Huu-Phuong} and {Nguyen Khanh-Chi} and {Duong Minh-Duc} and {Vu Thi-Hanh-Trang} and {Nguyen Dinh-Quang-Anh} and {Nguyen Duc-Huy} and {Nguyen Nho-Quoc-Viet} and {Huynh Quyet-Thang}},
  title  = {{MTEval}: A Benchmark and Empirical Evaluation of Test Adequacy Criteria for Metamorphic Testing},
  note   = {Manuscript in preparation. Code: \url{https://github.com/mteval-bench/mteval}},
  year   = {2026}
}

@misc{mteval2026dataset,
  author    = {{Nguyen Huu-Phuong} and {Nguyen Khanh-Chi} and {Duong Minh-Duc} and {Vu Thi-Hanh-Trang} and {Nguyen Dinh-Quang-Anh} and {Nguyen Duc-Huy} and {Nguyen Nho-Quoc-Viet} and {Huynh Quyet-Thang}},
  title     = {{MTEval} v1: Metamorphic Test Pairs, Coverage and Mutant Kill Matrices},
  publisher = {Zenodo},
  version   = {v1.0},
  year      = {2026},
  doi       = {10.5281/zenodo.24424157},
  url       = {https://doi.org/10.5281/zenodo.24424157}
}
```

---

## License

Code: Apache-2.0 ([LICENSE](LICENSE)). Dataset: CC-BY-4.0 (Zenodo record).
