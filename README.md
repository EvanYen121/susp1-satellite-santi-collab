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

## SUSP1's own VIPR array (verified against NC_028808.2)

| Property | Value |
|---|---|
| Coordinates | 29,169–29,229, **minus strand** |
| Units | 12, all 12 clean YNNGG |
| NN series | `AT,AA,GT,TC,AA,GC,GG,AA,TA,TT,CT,GT` |
| Target pattern | `ATNAANGTNTCNAANGCNGGNAANTANTTNCTNGT` |
| Flanking CDS | `YP_009199429.1` (AVU07_agp039, 195 aa, "hypothetical"), same strand, 28,474–29,061 |

No YNNGG run of ≥6 units exists anywhere on the plus strand. Which CDS is *vipr* is **not yet
confirmed** — 195 aa is small for a Cas7-like RAMP (~300 aa). See Phase 0 of the plan.

## Start here

**[`docs/2026-07-29_susp1_counter_targeting_plan.md`](docs/2026-07-29_susp1_counter_targeting_plan.md)** — the full plan.

Key points if you read nothing else:

1. **The compute problem inverts.** SUSP1 is only 90 kb, so "who targets SUSP1?" is seconds of
   compute given a guide set. The bottleneck is **guide-set coverage**, not search speed.
2. **The existing census is Enterobacteriaceae-blind** — 10 of 1,921 arrays. A negative result
   from it is *not* evidence of absence. Fresh discovery over the E. coli mobilome is mandatory.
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
