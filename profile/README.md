# fast-genetics

Faster rewrites of widely used statistical-genetics tools that give **the same results as the
original**, checked bit for bit on large validations. Each tool is one Linux binary with no
dependencies, also available as a container, and has an `AGENTS.md` that tells AI coding
agents and scripts how to run it.

## Why

If AI agents are to speed up scientific discovery, one of the nearest gains lies in the tools
science already trusts. A new method needs intensive human work before anyone can rely on it.
An established method that is made faster can be checked against itself.

fast-genetics is a collection of established tools, for now in genetics, rewritten where
their licences allow so that they cost far less time, memory and money, verified to give the
original's results, and documented so that an agent can run them correctly. The aim is to
speed up discovery and to open analyses that were too costly to run, for people and for the
agents that will do a growing share of scientific work.

## Tools

| Tool | Replaces | Same results | Speed-up | Validated on |
|---|---|---|---|---|
| [susie_fast](https://github.com/fast-genetics/susie_fast) | `susieR::susie_rss()` + `plink2 --r-unphased` | bit-identical with `--exact` (susieR 0.12.35 and 0.14.2) | 24x less CPU for the model fit | 2,460 regions and 1,408 synthetic fits |
| [cojo_fast](https://github.com/fast-genetics/cojo_fast) | GCTA-COJO (`gcta64 --cojo-*`) | GCTA 1.95.4's output files byte for byte with `--exact` | 56x less CPU over the validation | 4,996 runs |
| [coloc_fast](https://github.com/fast-genetics/coloc_fast) | the R package coloc (`coloc.abf()`, `finemap.abf()`, `coloc.bf_bf()`, `coloc.susie()`, `sensitivity()`), for many pairs at once | bit-identical with `--exact` (coloc 5.2.3) | 16x less CPU for a whole run, from the tables to the posteriors | 72,825 pairs |
| [ldsc_fast](https://github.com/fast-genetics/ldsc_fast) | LD score regression: `ldsc.py` (`--l2`, `--h2`, `--rg`, `--h2-cts`), `munge_sumstats.py`, `make_annot.py` | ldsc's output files byte for byte with `--exact` (CBIIT/ldsc, the Python 3 version) | LD scores 6x less CPU, 8.8x faster on four cores | 11.3 million LD scores of 22 chromosomes; munging and regressions of four GWAS |
| [mr_fast](https://github.com/fast-genetics/mr_fast) | TwoSampleMR (`harmonise_data()`, `mr()`, its sensitivity and multivariable analyses), MR-PRESSO, clumping with `ieugwasr::ld_clump()` | bit-identical with `--exact` (TwoSampleMR 0.7.14, MRPRESSO 1.0, PLINK 1.9) | about 43x less CPU on many small pairs, MR-PRESSO about 1,500x | 40,311 exposure-outcome pairs |
| [hyprcoloc_fast](https://github.com/fast-genetics/hyprcoloc_fast) | the R package hyprcoloc (`hyprcoloc()`, `cred.sets()`): multi-trait colocalisation, for one region with many traits or many regions in a table | bit-identical with `--exact` (hyprcoloc 0.0.2) | 28x less CPU over the validation, from the tables to the clusters (4.1x with `--exact`) | 37,838 rows of results of 8,988 regions |
| [popkin_fast](https://github.com/fast-genetics/popkin_fast) | the R package popkin (`popkin()`, `inbr()`, `fst()`, `pwfst()`): kinship and FST for a population of any structure, from a PLINK fileset | bit-identical (popkin 1.3.23), with and without `--exact` | 340x less CPU than popkin in R over the validation (7 to 10x with `mean_of_ratios`); 3 to 12x less than the authors' C++ popkin-suite with AVX2 | 336 result files of 42 runs on 1000 Genomes and simulated cohorts |
| [saige_fast](https://github.com/fast-genetics/saige_fast) | the first command of SAIGE (`createSparseGRM.R`): the sparse genetic relationship matrix from a PLINK fileset, also written for GCTA fastGWA, GRAB, GMMAT and STAAR | byte-identical (SAIGE 1.5.1) with `--exact`; the default adds the one pair of samples SAIGE never compares | 51x less CPU than SAIGE held to one thread over the 1000 Genomes campaign, 4 to 7x for 50,000 people and more; 400,000 people in 4.6 minutes on 32 threads | 291 runs: an answer key of 66 cases, 1000 Genomes, simulated cohorts up to 100,000 people |
| [plink_fast](https://github.com/fast-genetics/plink_fast) | PLINK 1.9's clumping (`--clump` with its options), LD matrix, LD table and `--ld`, and pruning (`--indep-pairwise`, `--indep-pairphase`), and plink2's LD matrix (`--r-unphased`), with the originals' command lines; clumping for many traits of a table and matrices for many regions in one run; also the library of PLINK routines the other tools use | the files of PLINK 1.9 v1.90b7.2 and plink2 2.0.0-b.1.4 byte for byte (one mode: no correction) | 4.4x less CPU per clumping on a panel of 8.55 million variants; 4,564 traits in 2 CPU seconds in one run, where one PLINK run per trait needs 3.4 each | an answer key of 43 runs, and 508 traits on the 1000 Genomes European panel; the LD matrix on synthetic data only |
| [pwcoco_fast](https://github.com/fast-genetics/pwcoco_fast) | PWCoCo: pair-wise conditional analysis and colocalisation of two sets of summary statistics, with a batch mode for one region against many data sets or many regions in a job table | GCTA-COJO's and coloc's methods by default (through cojo_fast and coloc_fast), each difference from PWCoCo named in a note; PWCoCo 1.1.1's output files byte for byte with `--exact` | 651x less CPU than PWCoCo (built as its README builds it) for one GWAS region against 60 traits in a batch, 311x for single pairs; default mode, 633-person reference panel, all measured | 1,663 runs on public data, an answer key of 954 cases, held-out reviews of 932 calls (`--exact`) and 179 calls (default mode) |
| [gemma_fast](https://github.com/fast-genetics/gemma_fast) | GEMMA: the relatedness matrix (`-gk`), its eigendecomposition (`-eigen`), the linear mixed model for one trait and for several (`-lmm 1` to `4`) and the linear model (`-lm`), from PLINK and BIMBAM files; many traits in one run | byte-identical (GEMMA 0.98.5) with `-exact`, but for the sign of NaN in runs whose results are all NaN; the default corrects eight errors of GEMMA | 4.3x less CPU than GEMMA over the public campaign (2.5x with `-exact`), on one thread | 679 outputs of 96 runs on 1000 Genomes with GEUVADIS traits and GEMMA's mouse data; an answer key of 137 runs; 2,540 odd command lines; a held-out review of 551 calls |

## Library

| Repository | Holds |
|---|---|
| [fast_core](https://github.com/fast-genetics/fast_core) | what every tool needs and none should write twice: parts of R's runtime reproduced bit for bit (random numbers, distribution functions, statistics, linear algebra in R's order), 80-bit arithmetic, the answer-key harness (the PLINK routines are in plink_fast). A library for the tools, not a tool to run |

**Agents:** how to run a tool is in the `AGENTS.md` of its repository. The method the tools
were made with is the [`port-tool` skill](https://github.com/fast-genetics/skills/blob/main/plugins/fast-genetics/skills/port-tool/SKILL.md)
of the organisation's [skills](https://github.com/fast-genetics/skills) repository.

The code was written by Claude (Anthropic's AI model) under the direction of the maintainers.
Please cite the original methods, which these tools only reimplement: the section "How to
cite" at the bottom of each tool's README lists their papers, and gives a sentence for the
methods of a paper that names the tool and its version.

## Acknowledgements

We thank [Modal](https://modal.com) for supporting this project with compute credits, and [Anthropic](https://www.anthropic.com) and [OpenAI](https://openai.com) for their great AI models.
