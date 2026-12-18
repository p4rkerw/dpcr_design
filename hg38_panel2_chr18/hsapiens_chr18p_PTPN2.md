# Human 18p · Copy number near PTPN2

**87 bp** · [chr18:12,921,484–12,921,570](https://genome.ucsc.edu/cgi-bin/hgTracks?db=hg38&position=chr18%3A12921484-12921570) (hg38) · [Panel overview](README.md)

- **Purpose** — Measure chromosome 18 short-arm copy number relative to CLCN6 on chr1.
- **Location** — Between PTPN2 and SEH1L, about 37 kb from PTPN2.
- **Design** — [Primer Express project](hs_chr18p_PTPN2.pxd) · [Shared settings](README.md#primer-express-settings) · Selected for testing on 2026-12-17.

## Primers and probe

| Primer or probe | Sequence (5′→3′) | Template position | nt | Tm (°C) | GC (%) |
| --- | --- | --- | ---: | ---: | ---: |
| Forward primer | `GACACCGAACAGGGATGGAAT` | 79→99 | 21 | 59.64 | 52.38 |
| Reverse primer | `AGGAAGACGTTCTGGTGCTGATA` | 165→143 | 23 | 58.90 | 47.83 |
| MGB probe | `TGCACATCACTGAGAGC` | 101→117 | 17 | 68.80 | 52.94 |

Positions refer to the [reference template](#reference-template), numbered from 1. Tm values come from Primer Express.

## Design workflow

### 1. Select a genomic region

We screened PTPN2 and 100 kb on each side for a unique copy number marker on [hg38 chr18:12,685,478–12,984,237](https://genome.ucsc.edu/cgi-bin/hgTracks?db=hg38&position=chr18%3A12685478-12984237).

- **Common variants** — We excluded sites in UCSC dbSNP155 Common to reduce the risk of allele dropout.
- **Repeats** — We excluded RepeatMasker annotations, simple repeats and segmental duplications to avoid multiple binding sites.
- **Structural variants** — We excluded regions listed in DGV Gold or the dbVar common tracks for global, gnomAD and 1000 Genomes data.
- **Mappability** — The Umap 24-mer score was 1 across the entire 263 bp window.

### 2. Extract the hg38 sequence

- **Selected window** — [chr18:12,921,406–12,921,668](https://genome.ucsc.edu/cgi-bin/hgTracks?db=hg38&position=chr18%3A12921406-12921668), plus strand, 263 bp, 47.91% GC.
- **Sequence source** — Codex helped extract the sequence from UCSC hg38, compare it with the local GRCh38 reference and format it for Primer Express.

#### Reference template

```fasta
>hg38 chr18:12921406-12921668 strand=+
AGGGTGTCTGGGCTTAATACAGTCACCTTGCAGCACCTAAGCCATGACACCTCAGCTATC
TGCGTGTAGCACAAGGAGGACACCGAACAGGGATGGAATGTGCACATCACTGAGAGCGTT
TTTATGTTGACTTTCCTCTCTGTATCAGCACCAGAACGTCTTCCTGTTAGCTTCAGTGGT
CTCTGTGTTGTCAAGGAAAATGACCCACAGTAACTGTCTACTCACCAGCTTTGCCTAAGT
CACACTTATAAGGCTCTTGATGC
```

### 3. Check the template with BLAT

BLAT found one exact full-length match in hg38.

| Query | Aligned bases | Identity | Strand | Genomic interval |
| --- | ---: | ---: | --- | --- |
| 263 bp | 263/263 | 100% | + | chr18:12,921,406–12,921,668 |

### 4. Select primers and an MGB probe

We used [TaqMan MGB Quantification](README.md#primer-express-settings) in Primer Express.

- **Reverse primer** — We added a 3′ A that pairs with T at template base 143. This interrupted terminal complementarity with the SRY reverse primer.
- **Primer placement** — We fixed the forward and reverse primers and required the amplicon to include bases 101–117, the probe site.
- **Primer Tm difference** — 0.73 °C using unrounded values.
- **Amplicon** — 47.13% GC, Tm 78.85 °C. Primer Express penalty 64.

## Specificity

### 5. Review gnomAD allele frequencies

- **Amplicon** — No variant in the 87 bp product had an overall alternate allele frequency ≥0.1% in gnomAD v4.1.1 genomes.
- **Primer 3′ ends** — No variant was reported in the last five bases at either primer’s 3′ end.

Only variants within primer or probe binding sites are shown. Bases are numbered from each oligo’s 5′ end. Alleles follow the hg38 plus strand.

| Binding site | Base | Variant | chr18 (hg38) | Alternate / total alleles | Frequency |
| --- | ---: | --- | --- | ---: | ---: |
| Forward primer | 6 | [rs2029864426](https://www.ncbi.nlm.nih.gov/snp/rs2029864426) | 12,921,489 C>T | 1/152,138 | 0.000657% |
| Forward primer | 8 | [rs1398016511](https://www.ncbi.nlm.nih.gov/snp/rs1398016511) | 12,921,491 A>G | 1/152,184 | 0.000657% |
| Forward primer | 9–10 (insertion) | [rs2029864435](https://www.ncbi.nlm.nih.gov/snp/rs2029864435) | 12,921,492 A>AC | 1/152,174 | 0.000657% |
| Forward primer | 14 | [rs1000989125](https://www.ncbi.nlm.nih.gov/snp/rs1000989125) | 12,921,497 G>A | 1/152,162 | 0.000657% |
| Reverse primer | 8 | [rs914829024](https://www.ncbi.nlm.nih.gov/snp/rs914829024) | 12,921,563 G>A | 4/152,108 | 0.00263% |
| Reverse primer | 9 | [rs536675658](https://www.ncbi.nlm.nih.gov/snp/rs536675658) | 12,921,562 C>G | 6/152,142 | 0.00394% |
| Reverse primer | 9 | [rs536675658](https://www.ncbi.nlm.nih.gov/snp/rs536675658) | 12,921,562 C>T | 16/152,260 | 0.0105% |
| Reverse primer | 14 | [rs1326437086](https://www.ncbi.nlm.nih.gov/snp/rs1326437086) | 12,921,557 C>A | 1/152,122 | 0.000657% |
| Reverse primer | 16 | [rs1297118579](https://www.ncbi.nlm.nih.gov/snp/rs1297118579) | 12,921,555 A>C | 1/152,150 | 0.000657% |
| Reverse primer | 18 | [rs1199406133](https://www.ncbi.nlm.nih.gov/snp/rs1199406133) | 12,921,553 G>A | 1/152,138 | 0.000657% |
| MGB probe | 1 (5′)† | [rs1470867132](https://www.ncbi.nlm.nih.gov/snp/rs1470867132) | 12,921,506 T>G | 1/152,210 | 0.000657% |
| MGB probe | 17 (3′) | [rs554487264](https://www.ncbi.nlm.nih.gov/snp/rs554487264) | 12,921,522 C>T | 9/152,228 | 0.00591% |

† gnomAD flags the single observation of rs1470867132 as uncertain.

### 6. Check predicted products with Primer-BLAST

Both primers matched the [87 bp target on NC_000018.10](https://www.ncbi.nlm.nih.gov/nucleotide/568815580?from=12921484&to=12921570&report=gbwithparts) exactly. Only the on-target section of the report was available.

| Primer-BLAST result | Forward primer | Reverse primer |
| --- | ---: | ---: |
| chr18 position (5′→3′) | 12,921,484→12,921,504 | 12,921,570→12,921,548 |
| Tm (°C) | 60.07 | 61.38 |
| Self-complementarity | 2 | 4 |
| 3′ self-complementarity | 2 | 2 |

### 7. Check the four-plex panel

- **Specificity** — The [local GRCh38 scan](README.md#four-plex-specificity) found only the four intended products with up to two mismatches per primer.
- **Dimers** — The [multiplex check](README.md#dimers) flagged no pairs at sensitivity 3 across all eight primers and four probes. The panel record also lists the sensitivity 2 results.
