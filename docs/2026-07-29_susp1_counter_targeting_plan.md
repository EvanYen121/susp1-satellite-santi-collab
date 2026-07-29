# Plan — find satellites/prophages whose vrRNAs target phage phiSUSP1

**Date:** 2026-07-29
**Question:** Which mobile elements (satellites, prophages) encode VIPR systems whose vrRNAs
target *Escherichia* phage phiSUSP1?
**Target genome:** `NC_028808.2` / `KT454805.2`, 90,743 bp, taxid 1718606.

This is the **reverse direction** of the preprint's analysis. They asked *what does SUSP1 target?*
(answer: a satellite phage, 18/20 vrRNAs). We ask *what targets SUSP1?*

---

## 0. Ground truth established (done)

SUSP1's own VIPR array, recovered directly from the deposited genome:

| Property | Value |
|---|---|
| Coordinates | 29,169–29,229, **minus strand** |
| Units | 12, **12/12 clean YNNGG** |
| Array | `TATGG TAAGG TGTGG TTCGG TAAGG TGCGG TGGGG TAAGG CTAGG TTTGG TCTGG TGTGG` |
| NN series | `AT,AA,GT,TC,AA,GC,GG,AA,TA,TT,CT,GT` |
| Target pattern | `ATNAANGTNTCNAANGCNGGNAANTANTTNCTNGT` |
| Flanking CDS | `YP_009199429.1` (AVU07_agp039, 195 aa, "hypothetical") at 28,474–29,061, same strand |

Array sits in the intergenic gap 29,062–29,511 (between `YP_009199429.1` and DNA ligase
`YP_009199430.1`). No YNNGG run of ≥6 units anywhere on the plus strand.

**Note:** which CDS is *vipr* is unconfirmed. 195 aa is small for a Cas7-like RAMP (~300 aa).
Needs an HMM/structure check — see Phase 0.

---

## 1. Five strategic facts that shape the plan

### 1.1 The compute problem inverts — and that's good news
The preprint's search was *guides → huge DB*. Ours is *huge guide set → one 90 kb genome*.
Given a guide set, scanning SUSP1 is **seconds**, not cluster-hours. Frame-reduce makes it exact:

> A target pattern `XXN XXN XXN…` has period 3 with the skip base at index ≡ 2 (mod 3).
> Delete every third base of the target at each of 3 offsets → the concatenated NN series
> becomes a **plain substring**. 2 strands × 3 offsets = 6 reduced strings of ~60 kb each.
> Aho-Corasick all guides in one pass.

**The bottleneck is guide-set coverage, not search.** Budget effort accordingly.

### 1.2 The 664 census contains no *Escherichia* at all — and neither flagship system

Verified at document level in `Kenny'sVIPRs.geneious` (665 documents, **664 unique
accessions** — this is the paper's census):

| Query | Documents in the 664 |
|---|---|
| phiSUSP1 / NC_028808 / KT454805 | **0** |
| *Escherichia*, any | **0** |
| *Pseudomonas fulva* | **0** (26 other *Pseudomonas*) |
| All Enterobacteriaceae | **2** — `MK295205.1` *Shigella* phage vB_SflM_004, `ON868915.1` *Salmonella* phage vB_SalM_SPJ41 |

Beware a red herring: `grep SUSP` on the Geneious file returns 6 hits, but they are all
PHASTER-style `note` qualifiers on vB_SflM_004's own CDSs (`vBSflM004_072/_079/_084`,
"similar to PHAGE_Escher_phiSUSP1_NC_028808") — phiSUSP1 as an annotation *reference*, not
a census entry.

**Why:** SUSP1 and *P. fulva* were the BLASTp **seeds** for the clade and target analyses
("The SUSP1 Vipr protein was used as a BLASTp query against NCBI NR ... resulting in 13 loci
that define the SUSP1 clade"). The 664 is the output of the separate discovery pipeline. Seeds
are not in the output. So this is by construction, not a data error.

**Two consequences.**

*For this project:* Arm A **cannot** find an E. coli satellite or prophage targeting SUSP1,
because the census contains no E. coli elements to find. An empty Arm A carries essentially no
information. Phase 3 is not the completeness arm, it is **the** arm. Compounded by audit
**D5/X1** — the <20 kb discovery filter excludes standalone small satellite contigs, exactly
the carrier class being hunted.

*For the paper:* the 664-locus census and the wet-lab validation are **disjoint datasets** —
they share zero loci. This strengthens audit item **O2** considerably: the two validated clades
are not narrow slices *of* the census, they sit entirely outside it.

### 1.2b Separate issue — 81 of the 664 contribute no array

`vipr_vrRNA_master_table.tsv` holds 1,921 arrays across **583** accessions. Diffing against
Kenny's 664: **81 (12.2%) present in Kenny contribute no array to the master table**, and 0 are
in the master table but not Kenny. The 81 skew toward `BK` third-party-annotation accessions
(36 of 84 BK dropped) with the remainder scattered across ~45 prefixes.

Cause not established by the diff alone — either the extraction lost them, or those loci carry
no annotated vrRNA. Worth resolving, because every census-wide statistic in the downstream work
is computed over 583, not 664.

### 1.3 The highest-prior candidate is already named in the paper
The Fig 4A satellite that SUSP1 targets with 18/20 vrRNAs. If that satellite encodes its own
VIPR aimed **back** at SUSP1, that is a reciprocal RNA-guided arms race — a genuinely new
result, and it is one contig away. Test it before any broad sweep.

### 1.4 Clonal self-targeting is the confounder that will generate false positives
The SUSP1 clade is 13 loci at >90% Vipr identity. A phiSUSP1-*relative* carries a near-identical
array, so its guides "target" SUSP1 **by clonal identity, not antagonism**. Two filters required:
- Exclude carriers with high nucleotide ANI to SUSP1 (start: >90% ANI over >50% of shorter genome).
- Exclude hits landing inside SUSP1's own VIPR locus (29,062–29,511) — that is the array
  matching itself.

Report these as a separate annotated class, don't silently drop them.

### 1.5 Composition-matched decoys already exist
INPHARED contains near-perfect size/host-matched negative controls for SUSP1 (90,743 bp):

| Accession | Length | Organism |
|---|---|---|
| `MK562502.1` | 90,227 bp | *Shigella* phage KPS64 |
| `MK562505.1` | 88,821 bp | *Shigella* phage Silverhawkium |
| `MK562504.1` | 87,998 bp | Enterobacteria phage CHB7 |

Expand to ~50 Enterobacteriaceae phages in the 80–100 kb band, GC-matched. Empirical FDR
= hits-on-decoys / hits-on-SUSP1. This is the null the audit says the paper never computed
(**T2/T8/X2**).

---

## 2. Local assets

| Asset | Path | Note |
|---|---|---|
| Master vrRNA table (1,921 arrays, patterns precomputed) | `Doudna Lab Evan/archive/01_VIPR_discovery_pipeline/data/vipr_vrRNA_master_table.tsv` | cols 18/19 = `target_pattern_fwd`/`_rc` |
| INPHARED genomes (34,076) | `Doudna Lab Evan/05_reference_databases/inphared/14Apr2025_genomes.fa.gz` | 643 MB |
| INPHARED pre-linearized | `.../inphared/seqs.txt` | 2.0 GB, one seq per line |
| INPHARED metadata | `.../inphared/14Apr2025_data.tsv.gz` | host, length, lifestyle |
| Variant (YNNG[C/T]) guides | `vipr-target-prediction/research/out/variant_guides.tsv` | + `variant_rg_patterns.txt` |
| Cluster guide patterns | `.../research/out/cluster_query_patterns.fa` | 611 rows meta |
| Reusable search recipe | `research/scripts/V2_variant_inphared_search.py` | `rg -f patterns` over `seqs.txt`; note `executable=CLAUDE` shim |
| Frame/HMM validation | `scripts/02b_frame_hmm_validation.py` | 97–100% concordant on clean arrays |
| Mining loci (~1,491 high-conf) | `VIPR-expansion/results/`, `VIPR-expansion/mining/` | |

**Missing locally:** geNomad, CheckV, VIBRANT, HMMER, BLAST+, seqkit, mmseqs, NCBI `datasets`.
No E. coli genome collection. SLURM scripts in `VIPR-expansion/scripts/` indicate cluster access —
plan Phase 3 for the cluster, Phases 1–2 run fine on the laptop.

---

## 3. Phased plan

### Phase 0 — Foundations (local, ~half day)

1. **Confirm the *vipr* CDS in SUSP1.** HMM/structure-check `YP_009199429.1` and
   `YP_009199428.1` against the 7 VIPR type representatives + Cas5/6/7 RAMP profiles
   (PDB 6IFN chain B/E, 6FJW chain A — the paper's own DALI queries). Also scan the whole
   90 kb for RAMP-like ORFs in case *vipr* is elsewhere and the array is orphan.
2. **Recover all SUSP1 vrRNAs, not just the one found.** The paper names vrRNA1 and vrRNA2
   and reports 41 vrRNAs across the 13-locus clade. Our ≥6-unit scan found one 12-unit array;
   re-scan with the relaxed variant scaffold (YNNG[C/T]) and a 3-unit floor to catch short
   or degenerate arrays.
3. ~~Resolve why phiSUSP1 is absent from the master table.~~ **Resolved — see §1.2.** phiSUSP1
   is absent from Kenny's 664 itself, by construction: it was the BLASTp seed, not a discovery
   hit. Nothing to fix here. The *remaining* open item is §1.2b (81 of 664 contribute no array),
   which is a real integrity question and should be resolved before quoting any census-wide
   statistic.
4. **Build the decoy panel.** ~50 Enterobacteriaceae phages, 80–100 kb, GC-matched to SUSP1,
   pulled from INPHARED metadata. Freeze the list before looking at any results.

**Gate:** *vipr* identity assigned or explicitly flagged unknown; full SUSP1 vrRNA set in hand.

---

### Phase 1 — Arm A: existing guides → SUSP1 (local, ~1 day)

Cheap, runs today, may answer the question outright.

1. **Build the matcher.** `susp1_target_scan.py`:
   - Input: any TSV with `target_pattern_fwd`, or a FASTA of patterns.
   - Frame-reduce SUSP1 → 6 reduced strings (2 strands × 3 offsets).
   - Aho-Corasick for exact hits; sliding-window Hamming for **partial** hits.
   - Output per hit: guide ID, carrier accession, strand, SUSP1 coords, `num_NN`,
     `NN_matched`/`num_NN`, skip-base identity string, overlapping CDS.
2. **Score, don't threshold.** Report the full NN-match distribution. For `num_NN` = 10–15,
   a full match is 20–30 paired bases → chance expectation ~1e-7 over the whole genome,
   so any exact hit is real. The action is all in partial matches, which is precisely where
   the paper's unjustified 80% cutoff lives. Emit a p-value per score level (Phase 4), not
   a hard cut.
3. **Run against:** the 1,921 census arrays, the variant guide set, and the ~1,491 mining loci.
4. **Apply the §1.4 clonal filters** and tabulate the three classes separately:
   *clonal-self*, *SUSP1-clade*, *non-clonal candidate*.

**Gate:** any non-clonal candidate → Phase 2/5 immediately. Zero hits → **expected**, given §1.2;
proceed to Phase 3 and do *not* write this up as absence.

---

### Phase 2 — The reciprocity test (local + light cluster, ~2 days)

The single highest-value experiment in this plan.

1. **Re-derive the Fig 4A satellite.** `data S3` was unavailable, so reconstruct it: run SUSP1's
   own vrRNA set (Phase 0.2) against E. coli genomes and find the locus 18/20 guides converge on.
   This doubles as an independent replication of the paper's flagship claim.
2. **Pull the satellite contig and scan it for a VIPR locus** — both arms independently:
   - *Protein:* HMM/BLASTp for Vipr + Vap.
   - *RNA:* YNNGG-array HMM (`02b_frame_hmm_validation.py`) + direct scaffold scan.
   Search both independently, then intersect — the Ace Lake cassette precedent shows arrays and
   proteins don't always co-occur as expected.
3. **If an array is found → decode its guides → scan SUSP1** (Phase 1 matcher). A hit here is
   the headline.
4. **Classify the satellite properly** (audit **N1**): apply a formal classifier — size,
   integrase presence, absence of self-encoded capsid/tail/portal/terminase, hijack genes —
   not two AlphaFold %ID numbers. Also settle whether it is ≥20 kb, which bears on D5/X1.

**Interpretive fork — decide the reading in advance:**

A satellite depends on its helper, so a satellite→helper hit is *not* automatically defense.
Where the hit lands decides the story:

| Hit location in SUSP1 | Reading |
|---|---|
| Regulatory / lysogeny-switch / promoter-proximal | **Timing control** — satellite tuning helper induction. Matches the paper's *P. fulva* result (lysogeny-switch regulators). |
| Essential replication or structural genes (DNA pol `YP_009199436`, ligase `YP_009199430`, HNH `YP_009199435`, terminase, portal) | **Antagonism** — genuine counter-attack / arms race. |

Pre-registering this prevents post-hoc storytelling.

---

### Phase 3 — Arm B: fresh discovery over the E. coli mobilome (cluster, ~1 week)

Fixes the §1.2 blindness. **No 20 kb filter anywhere in this arm** — that filter is what would
hide our target class.

1. **Assemble the search space:**
   - All RefSeq *E. coli* + *Shigella* + *Salmonella* genomes (complete + draft).
   - Enterobacteriaceae phages from INPHARED (host field), no length floor.
   - PLSDB plasmids — P4-like satellites are plasmid-ish.
   - Curated known E. coli satellites (P4 and relatives) as a positive-control set.
2. **Predict prophages/satellites:** geNomad + CheckV; VIBRANT or PHASTEST as a second caller.
   Keep the union, record which caller found what.
3. **VIPR-scan every predicted element**, protein arm and RNA arm independently (as Phase 2.2).
4. **Decode new arrays → guides → Phase 1 matcher against SUSP1.**
5. **Classify every carrier** that yields a SUSP1-targeting guide: satellite / prophage /
   free phage / cellular, with the formal classifier and its evidence recorded.

---

### Phase 4 — Statistics (runs *with* Phases 1–3, never after)

The audit's harshest finding is that the paper's instrument was never calibrated. Do not repeat it.

1. **Guide-side permutation null.** Shuffle each guide's NN order 1,000× — preserves length and
   NN composition exactly, destroys sequence identity. Gives a per-guide null score distribution
   and hence a real p-value at every NN-match level.
2. **Target-side decoy null.** Same guide set against the ~50 matched decoys (§1.5).
   Empirical FDR at each threshold.
3. **Analytic sanity check.** Per-position match probability from SUSP1's actual dinucleotide
   frequencies at paired positions × 90,743 × 2 strands × 3 frames.
4. **Report a score-vs-p-value curve.** No single threshold, and explicitly no bare 80% cutoff.
5. **Skip-base tabulation** (audit **O5**). All wet-lab validation used skip base = G. Report the
   skip-base distribution of every hit; a non-G-heavy hit set means the validated mechanism may
   not apply.

---

### Phase 5 — Functional annotation of hits

1. Map each hit to SUSP1's annotation (all CDS are `YP_00919xxxx`; several are hypothetical,
   which is itself informative).
2. Distance to nearest predicted promoter — the paper's Fig 3E/F repression worked
   promoter-proximal, so promoter-proximal hits are mechanistically privileged.
3. Strand bookkeeping. Per the Triplex preprint, VIPR binds **dsDNA (with unwinding) and ssRNA**.
   dsDNA targeting makes both strands legitimate; RNA targeting restricts to mRNA sense.
   Record which model each hit is consistent with.
4. Expression evidence for the carrier's vrRNA where sRNA-seq exists (Fig S20 covers types I/III/V).

---

### Phase 6 — Synthesis

1. **Bipartite targeting graph** over SUSP1, its satellite, and E. coli MGEs. Look for mutual
   edges — reciprocal targeting is the arms-race signature.
2. **Wet-lab handoff** if a candidate survives: EMSA for the carrier RNP against the SUSP1 target
   site; plaque assay for SUSP1 on a host carrying the candidate VIPR (the paper's own λ/*cro*
   assay is the template, and it gave 5 logs).
3. **Write the negative honestly if it is negative.** "No non-clonal VIPR guide in the searched
   space targets SUSP1 above chance" is publishable and useful — but only stated with Phase 3's
   coverage and Phase 4's nulls behind it.

---

## 4. Failure modes to guard against

| Risk | Mitigation |
|---|---|
| Clonal self-targeting inflates hits | §1.4 ANI + locus-overlap filters; report classes separately |
| Census blindness read as absence | Phase 3 mandatory before any negative claim |
| 20 kb filter hides satellites | No length floor anywhere in Arm B |
| Threshold shopping | Freeze decoy panel and score curve before inspecting hits |
| Satellite call by %ID eyeballing | Formal classifier (audit N1) |
| Satellite→helper hit over-read as defense | Pre-registered interpretive fork (Phase 2) |
| Staggered/overlapping array boundaries | Enumerate valid parses for staggered loci; measure hit sensitivity to the choice (audit R4) |

---

## 5. Order of operations

```
Phase 0 (half day, local)  ──► Phase 1 (1 day, local)  ──► Phase 2 (2 days) ──► Phase 5/6
                                      │                          │
                                      └──► Phase 3 (1 wk, cluster) ──┘
                            Phase 4 runs continuously alongside 1–3
```

Start with Phases 0–2 on the laptop. They are cheap, and Phase 2 alone could produce the
headline result. Phase 3 is the expensive completeness arm and can be queued in parallel
once the Phase 0 guide set is frozen.

---

## 6. Does the element have to target the *vipr* locus? — No.

Short answer: **no, and it doesn't even have to target SUSP1's genome at all.** This has three
concrete consequences for the plan, plus one testable prediction that is arguably better than
the primary search.

### 6.1 The mechanism space

| # | Mechanism | Targets *vipr* locus? | Targets SUSP1 genome? | Visible to a vrRNA search? |
|---|---|---|---|---|
| A | Silence/destroy SUSP1's *vipr* CDS, its promoter, or its array — **disarm** | yes | yes | **yes** |
| B | Hit SUSP1 essential genes (terminase, portal, DNA pol `YP_009199436`, ligase `YP_009199430`, HNH `YP_009199435`, capsid, tail) — **kill** | no | yes | **yes** |
| C | Hit SUSP1 regulatory / lysogeny-switch genes — **control** (the *P. fulva* precedent) | no | yes | **yes** |
| D1 | **Anti-VIPR protein** (Acr-analogue): binds Vipr, blocks vrRNA loading, blocks filament nucleation, occludes the 3′ pseudoknot, or degrades vrRNA | no | no | **no** |
| D2 | **Target-site escape**: satellite mutates the sites SUSP1's guides hit | no | no | **no** (but see §6.4) |
| D3 | **Decoy sequestration**: encode a high-affinity decoy array that soaks up VIPR RNPs | no | no | partly — looks like an orphan array |
| D4 | **Guide hijacking**: carry a vrRNA array but *no* Vipr protein, and load guides onto SUSP1's own Vipr | no | yes | **yes**, if we don't require a co-located protein |
| D5 | DNA modification / occlusion blocking VIPR target engagement | no | no | **no** |
| D6 | Superinfection exclusion, receptor blocking, abortive infection | no | no | **no** |
| D7 | Any orthodox defense system (RM, BREX, Gabija, retron, Thoeris) aimed at SUSP1 | no | no | **no** |
| E | Modify a host factor SUSP1 requires | no | no | **no** |

Mechanisms A–C and D4 are what the Phase 1–3 search finds. Everything in D1–D3, D5–D7, E is
**structurally invisible** to any guide-based search, no matter how complete.

### 6.2 Consequence 1 — a focused *vipr*-locus scan is statistically much stronger

If the disarm strategy (A) is in play, the relevant search space is not 90,743 bp but the
~2–3 kb comprising the *vipr* CDS, the array region (29,062–29,511), the operon promoter, and
any *vap* gene. That cuts the multiple-testing burden **~30–45×**, so a weaker NN match clears
the same FDR.

Run this as a **pre-registered focused test** with its own threshold, separate from the
genome-wide scan — declared before looking at results, so it is not threshold shopping.
Note also that an element pursuing (A) is under stronger selection for precision than one
pursuing (B): disarming is all-or-nothing, whereas killing has many redundant target choices.

Caveat: the array itself is a low-complexity YNNGG repeat and an awkward thing to target
specifically. The *vipr* CDS, its mRNA, and its promoter are the more plausible disarm sites.

### 6.3 Consequence 2 — "effective" is conditional on the carrier's VIPR type

The paper's own dichotomy: types I/II **repress** transcriptionally; types III–V encode predicted
nucleases and **destroy**. Fig 3E/F showed that reprogrammed guides repressed GFP *only* when
retargeted promoter-proximal. So position requirements differ by type:

- **Repressor-type carrier** → only promoter-proximal hits are plausibly effective. A mid-CDS
  hit is probably inert, and should be scored down.
- **Nuclease-type carrier** → position is largely irrelevant; a mid-CDS hit is fully effective.

So: **type the carrier's VIPR first, then apply the position expectation appropriate to that
type.** Do not apply one positional prior to all hits. (Caveat, per audit **N2**: the nuclease
assignment for types III–V is structure-predicted with zero biochemistry, so treat the
"destroy" branch as provisional.)

### 6.4 Consequence 3 — the escape signature is a better test than the primary search

Mechanism D2 leaves a **computable, highly specific footprint**, and it is the cleanest
prediction in this whole plan.

VIPR pairing is 2 nt paired, 1 nt skipped. If a satellite is under selection to escape SUSP1's
guides, escape mutations should be **enriched at paired positions and absent at skip positions**
— a period-3 signature in the divergence pattern, phased to the guide.

Test: take the satellite sites SUSP1's 41 guides target, align homologues across many E. coli
genomes, and compare substitution rate at paired vs. skip positions within the target footprint,
against flanking sequence as the local background.

- Paired-position rate ≫ skip-position rate, phased to the guide → **strong evidence of an
  active arms race**, even if no counter-VIPR exists anywhere.
- Rates equal → no detectable escape selection.

Controls that matter: synonymous vs. non-synonymous partitioning if the footprint is coding
(the period-3 pairing pattern can alias onto codon structure — this is real and must be
handled, cf. `V3_codon_alignment_test.py` in `research/scripts/`), plus the same measurement on
non-targeted homologous regions.

This is worth running **in parallel with Phase 1**, not after. It is cheap, it is independent of
guide-set coverage, and it can return a positive even if the primary search is empty.

### 6.5 Consequence 4 — the negative result gets narrower

Revise the Phase 6.3 wording. A null from Phases 1–3 supports only:

> "No non-clonal VIPR **guide** in the searched space targets SUSP1 above chance."

It does **not** support "nothing counters SUSP1." Mechanisms D1–D3, D5–D7, and E remain wholly
untested by that search. State the mechanism scope explicitly alongside any negative.

### 6.6 Added scope — Arm C (runs parallel to Arm B)

1. **Don't require array–protein co-location.** Score orphan arrays (no adjacent Vipr) as
   first-class candidates — they are the signature of both D3 (decoy) and D4 (guide hijacking).
   D4 is the most elegant possibility on the table: it turns SUSP1's own machine against SUSP1.
   Our existing pipelines that intersect protein and RNA evidence would discard exactly these,
   so search the two arms independently and keep the RNA-only set.
2. **Anti-VIPR candidate screen (D1).** In satellites/prophages that co-occur with VIPR-carrying
   phages, look for small ORFs (<150 aa) that are (i) unannotated, (ii) enriched in
   VIPR-adjacent elements relative to VIPR-free ones. This is the standard guilt-by-association
   Acr-discovery logic. Exploratory, cheap to set up, high ceiling.
3. **Defense-system census (D6/D7).** Run PADLOC / DefenseFinder over every candidate carrier.
   If a satellite counters SUSP1 by orthodox means, this finds it and the vrRNA search never would.
4. **Modification check (D5).** Where PacBio/ONT data exist for candidate carriers, check for
   methylation marks; low priority, opportunistic only.

Arm C's items 1 and 3 are cheap and should be treated as core, not optional. Item 2 is
speculative but is the mechanism most likely to be the real answer if the guide search comes
up empty.
