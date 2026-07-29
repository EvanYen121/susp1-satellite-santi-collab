# susp1-satellite-santi-collab

Searching for satellites and prophages whose VIPR systems target *Escherichia* phage **phiSUSP1**.

This is the **reverse direction** of the VIPR discovery preprint. That work asked *what does
SUSP1 target?* — answer: a satellite phage, 18/20 vrRNAs converging (Fig 4A). We ask **what
targets SUSP1?**, and whether the arms race is reciprocal.

## Target genome

| Property | Value |
|---|---|
| RefSeq | `NC_028808.2` |
| GenBank | `KT454805.2` |
| Organism | *Escherichia* phage phiSUSP1 (taxid 1718606) |
| Length | 90,743 bp |

The accession is not printed anywhere in the preprint; it was identified from the methods'
`SUSP1φ` naming and confirmed by locating the VIPR array in the deposited sequence.

## SUSP1's VIPR locus (verified against NC_028808.2)

Reproduce with `scripts/00_fetch_target.py` then `scripts/01_scan_arrays.py`.

**Two** confident vrRNA arrays, both on the **minus strand**, coordinates 1-based inclusive:

| Array | Coords | Units | Scaffold | NN series |
|---|---|---|---|---|
| **vrRNA-A** | 27,890–27,969 | **16** | 14 clean YNNGG, 1 variant YNNG[T] (unit 4), 1 degenerate (unit 11) | `AA,TG,CT,GT,AA,TG,AA,GC,TT,GT,TT,CT,GC,CT,TT,AT` |
| **vrRNA-B** | 29,170–29,229 | **12** | 12/12 clean YNNGG | `AT,AA,GT,TC,AA,GC,GG,AA,TA,TT,CT,GT` |

Target patterns (period-3, skip base at index ≡ 2 mod 3):

```
vrRNA-A  AANTGNCTNGTNAANTGNAANGCNTTNGTNTTNCTNGCNCTNTTNAT
vrRNA-B  ATNAANGTNTCNAANGCNGGNAANTANTTNCTNGT
```

### Locus architecture

`YP_009199429.1` (AVU07_agp039, 195 aa, annotated "hypothetical") lies at 28,474–29,061 on the
**same strand, between the two arrays**. Reading 5'→3' along the minus strand:

```
vrRNA-B (12u)  ->  YP_009199429.1  ->  vrRNA-A (16u)
29,229-29,170      29,061-28,474       27,969-27,890
```

Array–gene–array is a coherent VIPR operon architecture and is strong circumstantial support for
`YP_009199429.1` being *vipr*. Still **not confirmed** — 195 aa is small for a Cas7-like RAMP
(~300 aa), so it needs an HMM/structure check (Phase 0.1).

### Two things the scan settled

**Array boundaries are parse-dependent — audit item R4, in the flagship system.** vrRNA-A is one
16-unit array interrupted by a single broken unit (`TTTTG` at 27,915–27,919, pos3=T). A strict
5-nt chainer reports it as *two* arrays of 10 and 5, with different NN series and therefore
different predicted targets. `01_scan_arrays.py` bridges up to one bad unit and flags it in
`degenerate_units` rather than silently trusting its NN.

**Signal vs. noise is null-backed, not eyeballed.** With bridging and a 4-unit floor the scan
returns 242 runs, almost all noise. A 20-replicate composition-matched shuffle separates them:

| Units | Observed | Null mean | Verdict |
|---|---|---|---|
| 16 | 1 | 0.00 | **real** |
| 12 | 1 | 0.00 | **real** |
| 7 | 2 | 0.60 | not called (p ≈ 0.1) |
| 6 | 3 | 4.70 | noise |
| 5 | 24 | 36.15 | noise |
| 4 | 211 | 246.90 | noise |

So: exactly two arrays, and **nothing real on the plus strand** (best plus-strand run is 6 units,
below null). Note the two 7-unit runs sit at 27,619–27,653 and 27,787–27,821 — immediately
upstream of vrRNA-A. Suggestive of a decayed array extension, but the null does not support
calling them, so they are left uncalled.

## Start here

**[`docs/2026-07-29_susp1_counter_targeting_plan.md`](docs/2026-07-29_susp1_counter_targeting_plan.md)** — the full plan.

Key points if you read nothing else:

1. **The compute problem inverts.** SUSP1 is only 90 kb, so "who targets SUSP1?" is seconds of
   compute given a guide set. The bottleneck is **guide-set coverage**, not search speed.
2. **phiSUSP1 is not in the paper's 664, and neither is *P. fulva*.** The 664 census contains
   **zero *Escherichia*** documents and only 2 Enterobacteriaceae accessions. Both flagship
   systems were BLASTp *seeds*, not discovery hits — so the census and the wet-lab validation
   are disjoint datasets. An empty result from the existing census therefore carries almost no
   information; fresh E. coli mobilome discovery is the whole game. See §1.2 of the plan.
3. **Highest-prior candidate**: the Fig 4A satellite SUSP1 already targets. If it targets back,
   that's a reciprocal RNA-guided arms race.
4. **Clonal self-targeting is the main false-positive source.** The SUSP1 clade is 13 loci at
   >90% Vipr identity; their guides "hit" SUSP1 by identity, not antagonism.
5. **An element does not need to target the *vipr* locus — or SUSP1's genome at all — to be
   effective.** See §6 of the plan for the mechanism space, and §6.4 for the escape-signature
   test, which can return a positive even if the primary guide search is empty.

## Layout

```
docs/       plans, decisions, findings
scripts/    analysis code
data/       inputs — gitignored, keep large DBs out of version control
results/    outputs — gitignored except summary tables
notebooks/  exploratory
```

## Data policy

`data/` and `results/` are gitignored apart from `.gitkeep` and small summary tables. Large
reference databases (INPHARED ~2.5 GB, IMG/VR) stay on local disk and the cluster — never
committed. **Unpublished preprints and manuscript PDFs are gitignored and must not be
committed to this repo.**

Large local inputs referenced by the plan live under `~/Downloads/Doudna Lab Evan/` — see the
asset table in §2 of the plan for exact paths.

## Related local repos

- `~/vipr-target-prediction` — guide decoding, frame/HMM validation, INPHARED search machinery
- `~/VIPR-expansion` — mining loop, tree building, geNomad validation, cluster job scripts
