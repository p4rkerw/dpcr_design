# Human chr18 dPCR panel (hg38)

**QuantStudio Absolute Q** · Four-plex genomic DNA assay · Design selected 2026-12-17

## Panel

| Assay design | Role | Product | Dye |
| --- | --- | ---: | --- |
| [chr1 · CLCN6](../hsapiens_chr1_CLCN6.md) | Copy number reference | 75 bp | VIC |
| [chrY · SRY](../hsapiens_chrY_SRY.md) | Loss of Y | 75 bp | FAM |
| [18p · near PTPN2](hsapiens_chr18p_PTPN2.md) | Short-arm marker | 87 bp | ABY (proposed) |
| [18q · near SMAD2](hsapiens_chr18q_SMAD2_SMAD4.md) | Long-arm marker | 78 bp | Cy5 (proposed) |

- **chr1 and chrY sequences** — [Human dPCR primer and probe workbook](../human_dpcr_primers_v5.xlsx) (Parker Wilson, v5). See rows 5 and 7 of `Primer-Probe Interactions` (D probe, E forward, F reverse).
- **18p and 18q sequences** — Follow the assay links above for primers, probes and reference sequences. All hg38 coordinates are 1-based and inclusive.

## Rationale

HPAP ductal cells showed lower scATAC signal and scRNA expression across chr18. The panel measures **18p/chr1** and **18q/chr1** separately.

- **Both ratios decrease** — This would support whole-chromosome loss alongside the single-cell evidence.
- **Only one ratio decreases** — Consider a local copy number change or allele dropout.

## Primer Express settings

Both chr18 projects use **TaqMan MGB Quantification**.

| Parameter | 18p | 18q |
| --- | --- | --- |
| Primer length | 18–23 nt | 18–22 nt |
| Primer GC | 45–55% | 50–60% |

### Shared settings

- **Primers** — Optimal length 20 nt. Tm 58–60 °C, optimum 59 °C, maximum pair difference 1 °C.
- **Primer 3′ end** — At most two G/C bases in the last five bases. GC clamp set to 0.
- **Primer site uniqueness** — Maximum 75% match, 9 consecutive matches overall and 7 at the 3′ end.
- **MGB probes** — 13–25 nt, Tm 68–70 °C, GC 30–80%. Exclude 5′ G and favor more C’s than G’s.
- **Composition** — Up to 3 consecutive G’s and no ambiguous bases in primers or probes.
- **Secondary structure** — Up to 3 consecutive base pairs in primers and 4 in probes. Maximum 8 total for either.
- **Amplicons** — 75–150 bp, Tm 0–85 °C, up to 200 candidate sets.

## Validation

### Genomic context

- **Mapping** — Each template had one exact full-length BLAT match and a Umap 24-mer score of 1 throughout.
- **Common variants and repeats** — Neither template overlapped dbSNP155 Common, RepeatMasker, simple repeats or segmental duplications.
- **Structural variants** — Neither template overlapped DGV Gold or the dbVar common global, gnomAD or 1000 Genomes tracks.
- **Rare variants and Primer-BLAST** — See the [18p](hsapiens_chr18p_PTPN2.md#specificity) and [18q](hsapiens_chr18q_SMAD2_SMAD4.md#specificity) records for gnomAD v4.1.1 genome variants and primer alignments.

### Four-plex specificity

- **Result** — The local GRCh38 scan found only the four intended products. Each contained an exact match to its own probe.
- **Search limits** — All eight primers, inward-facing sites without overlap, products up to 4,000 bp and up to two mismatches per primer without gaps.
- **18q** — The two potential chr6 products flagged by Primer-BLAST exceeded the local mismatch limit.

### Dimers

[Thermo Fisher Multiple Primer Analyzer](https://www.thermofisher.com/us/en/home/brands/thermo-scientific/molecular-biology/molecular-biology-learning-center/molecular-biology-resource-library/thermo-scientific-web-tools/multiple-primer-analyzer.html) reported **no self-dimer or cross-dimer warnings**.

A local check using the analyzer’s scoring code counted distinct flagged pairs, including self-pairs.

| Sensitivity | 8 primers | 8 primers + 4 probes |
| --- | ---: | ---: |
| 3 | 0 | 0 |
| 2 | 5 | 11 |

**Primer-only flags at sensitivity 2**

- **Self-dimers** — The SRY forward and reverse primers each showed self-complementarity.
- **Cross-dimers** — The 18p reverse primer paired with the CLCN6 forward, SRY forward and 18q reverse primers. None had more than three consecutive complementary bases reaching a primer 3′ end.

## Panel sequences

[Excel workbook](human_chr18_dpcr_panel.xlsx) · All sequences are written 5′→3′.

| Assay | Forward primer | Reverse primer | MGB probe |
| --- | --- | --- | --- |
| chr1 · CLCN6 | `ACGTGGCGGATGAAAGTCA` | `GATCCACCCAGCCACCCTATA` | `TGCTTCCATAGCCATCA` |
| chrY · SRY | `TGTGCCTCCTGGAAGAATGG` | `GATCAGCAAGCAGCTGGGATA` | `CATTTTTCGGCTTCAGTAAG` |
| 18p · near PTPN2 | `GACACCGAACAGGGATGGAAT` | `AGGAAGACGTTCTGGTGCTGATA` | `TGCACATCACTGAGAGC` |
| 18q · near SMAD2 | `GGCAGCAAGGCCCTAAACT` | `TCCTAAGGGTAACCGCAACAAG` | `TGCCCAGAACATAACT` |
