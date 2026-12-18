# Human 18q · Copy number near SMAD2

**78 bp** · [chr18:47,931,911–47,931,988](https://genome.ucsc.edu/cgi-bin/hgTracks?db=hg38&position=chr18%3A47931911-47931988) (hg38) · [Panel overview](README.md)

- **Purpose** — Measure chromosome 18 long-arm copy number relative to CLCN6 on chr1.
- **Location** — About 1 kb from SMAD2 and 3.1 Mb from SMAD4 (UCSC RefSeq Curated).
- **Design** — [Primer Express project](hs_chr18q_SMAD2_4.pxd) · [Shared settings](README.md#primer-express-settings) · Selected for testing on 2026-12-17.

## Primers and probe

| Primer or probe | Sequence (5′→3′) | Template position | nt | Tm (°C) | GC (%) |
| --- | --- | --- | ---: | ---: | ---: |
| Forward primer | `GGCAGCAAGGCCCTAAACT` | 158→176 | 19 | 58.02 | 57.89 |
| Reverse primer | `TCCTAAGGGTAACCGCAACAAG` | 235→214 | 22 | 59.15 | 50.00 |
| MGB probe | `TGCCCAGAACATAACT` | 183→198 | 16 | 68.69 | 43.75 |

Positions refer to the [reference template](#reference-template), numbered from 1. Tm values come from Primer Express.

## Design workflow

### 1. Select a genomic region

We screened the interval spanning SMAD2 and SMAD4 for a unique copy number marker on [hg38 chr18:47,808,957–51,085,042](https://genome.ucsc.edu/cgi-bin/hgTracks?db=hg38&position=chr18%3A47808957-51085042).

- **Common variants** — We excluded sites in UCSC dbSNP155 Common to reduce the risk of allele dropout.
- **Repeats** — We excluded RepeatMasker annotations, simple repeats and segmental duplications to avoid multiple binding sites.
- **Structural variants** — We excluded regions listed in DGV Gold or the dbVar common tracks for global, gnomAD and 1000 Genomes data.
- **Mappability** — The Umap 24-mer score was 1 across the entire 356 bp window.

### 2. Extract the hg38 sequence

- **Selected window** — [chr18:47,931,754–47,932,109](https://genome.ucsc.edu/cgi-bin/hgTracks?db=hg38&position=chr18%3A47931754-47932109), plus strand, 356 bp, 46.63% GC.
- **Location** — The project name includes SMAD4. The selected sequence maps near SMAD2.
- **Sequence source** — Codex helped extract the sequence from UCSC hg38, compare it with the local GRCh38 reference and format it for Primer Express.

#### Reference template

```fasta
>hg38 chr18:47931754-47932109 strand=+
GTAAAAATGATATCAATAATCCATGTCCCGAAGGGTCTTTGTGAAGTCTAAAAGAAACAT
CTGTCACGATGTCCCTTAATGGCTGGGATATCTTCCCTTCCCCTTTTCTCCACTGTTGCG
ACGATTAGGCCCCAACTTGCACATCTGCCCTACAGGAGGCAGCAAGGCCCTAAACTTACG
GCTGCCCAGAACATAACTGCACCCAGGGAAAACCTTGTTGCGGTTACCCTTAGGAACACC
CAAGCCTCTGCTGACAAAATATTGAGCCCAACTAATCACATCAGGTGTTTACTATGCACC
CACTGTGACACAGGCAGGGAGTACCGTAGAACTAAAGTTGAAAAGAAACTTAGGTT
```

### 3. Check the template with BLAT

BLAT found one exact full-length match in hg38.

| Query | Aligned bases | Identity | Strand | Genomic interval |
| --- | ---: | ---: | --- | --- |
| 356 bp | 356/356 | 100% | + | chr18:47,931,754–47,932,109 |

### 4. Select primers and an MGB probe

We used [TaqMan MGB Quantification](README.md#primer-express-settings) in Primer Express.

- **Selection** — We chose a short 78 bp product with a 16 nt probe at bases 183–198. The primers and probe gave no dimer warnings with CLCN6 and SRY at sensitivity 3.
- **Primer Tm difference** — 1.13 °C, slightly above the 1 °C setting. Primer Express displays rounded values of 58 and 59 °C.
- **Amplicon** — 53.85% GC, Tm 81.62 °C. Primer Express penalty 18.

## Specificity

### 5. Review gnomAD allele frequencies

- **Amplicon** — No variant in the 78 bp product had an overall alternate allele frequency ≥0.1% in gnomAD v4.1.1 genomes.
- **Primer 3′ ends** — The only variant in the last five bases of either primer was rs527525338 at the forward primer’s 3′ end.

Only variants within primer or probe binding sites are shown. Bases are numbered from each oligo’s 5′ end. Alleles follow the hg38 plus strand.

| Binding site | Base | Variant | chr18 (hg38) | Alternate / total alleles | Frequency |
| --- | ---: | --- | --- | ---: | ---: |
| Forward primer | 7 | [rs2035043093](https://www.ncbi.nlm.nih.gov/snp/rs2035043093) | 47,931,917 A>G | 1/152,150 | 0.000657% |
| Forward primer | 9 | [rs992597257](https://www.ncbi.nlm.nih.gov/snp/rs992597257) | 47,931,919 G>A | 1/152,168 | 0.000657% |
| Forward primer | 10 | [rs1269528525](https://www.ncbi.nlm.nih.gov/snp/rs1269528525) | 47,931,920 G>A | 1/152,136 | 0.000657% |
| Forward primer | 10 | [rs1269528525](https://www.ncbi.nlm.nih.gov/snp/rs1269528525) | 47,931,920 G>T | 1/152,254 | 0.000657% |
| Forward primer | 12 | [rs2035043367](https://www.ncbi.nlm.nih.gov/snp/rs2035043367) | 47,931,922 C>T | 1/152,154 | 0.000657% |
| Forward primer | 13 | [rs982590443](https://www.ncbi.nlm.nih.gov/snp/rs982590443) | 47,931,923 C>T | 6/152,184 | 0.00394% |
| Forward primer | 19 (3′) | [rs527525338](https://www.ncbi.nlm.nih.gov/snp/rs527525338) | 47,931,929 T>C | 1/152,302 | 0.000657% |
| Reverse primer | 2 | [rs547484762](https://www.ncbi.nlm.nih.gov/snp/rs547484762) | 47,931,987 G>A | 1/152,276 | 0.000657% |
| Reverse primer | 7 | [rs1295786525](https://www.ncbi.nlm.nih.gov/snp/rs1295786525) | 47,931,982 C>T | 1/152,192 | 0.000657% |
| Reverse primer | 12 | [rs962456550](https://www.ncbi.nlm.nih.gov/snp/rs962456550) | 47,931,977 T>C | 2/152,170 | 0.00131% |
| Reverse primer | 13 | [rs1228165688](https://www.ncbi.nlm.nih.gov/snp/rs1228165688) | 47,931,976 G>C | 1/152,182 | 0.000657% |
| Reverse primer | 14 | [rs1286780065](https://www.ncbi.nlm.nih.gov/snp/rs1286780065) | 47,931,975 G>C | 1/152,140 | 0.000657% |
| MGB probe | 3 | [rs1455851205](https://www.ncbi.nlm.nih.gov/snp/rs1455851205) | 47,931,938 C>T | 1/152,178 | 0.000657% |

### 6. Check predicted products with Primer-BLAST

Primer-BLAST found the exact [78 bp target on NC_000018.10](https://www.ncbi.nlm.nih.gov/nucleotide/568815580?from=47931911&to=47931988&report=gbwithparts) and two potential chr6 products in the human primary assembly. The search included products up to 4,000 bp.

| GRCh38 interval | Product | Primer mismatches (left / right) | Fewest probe mismatches |
| --- | ---: | ---: | ---: |
| chr18:47,931,911–47,931,988 | 78 bp | 0 / 0 | 0 |
| chr6:8,652,289–8,653,255 | 967 bp | 4 / 3 | 5 |
| chr6:34,561,580–34,565,429 | 3,850 bp | 4 / 3 | 5 |

- **chr6 predictions** — Each product uses the forward primer twice, with a 3′ terminal mismatch at one site.
- **Probe comparison** — We checked both strands between the primer sites without gaps. The closest match in each chr6 product had five mismatches.

| Primer-BLAST result | Forward primer | Reverse primer |
| --- | ---: | ---: |
| Tm (°C) | 60.30 | 60.29 |
| Self-complementarity | 5 | 5 |
| 3′ self-complementarity | 1 | 0 |

### 7. Check the four-plex panel

- **Specificity** — The [local GRCh38 scan](README.md#four-plex-specificity) found only the four intended products with up to two mismatches per primer.
- **Dimers** — The [multiplex check](README.md#dimers) flagged no pairs at sensitivity 3 across all eight primers and four probes. The panel record also lists the sensitivity 2 results.
