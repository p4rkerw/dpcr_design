# Introduction
Tnfrsf12a is associated with DCLK1 expression in human cell lines.

# Primer:
- Fwd: 5'-CGCTGGTTTCTGGTTTCCTG-3'
- Rev: 5'-TGGACGATGAATGGGCACC-3'
- Product length:  146 bp

# Design details:
1. Go to GenBank (https://www.ncbi.nlm.nih.gov/gene/302965/) to review gene and isoforms. There is sharing between two isoforms exons (NM_181086.3, approximately from 124-480, I relaxed the end a little bit).
2. Go to Primer Blast, input the following. Note that we might need to tweak intro/exon-spanning settings to find the best primer-pairs.
   - Template: NM_181086.3. Range: 180-480bp
    - Product size: 80-250
    - Number of Primer pairs to return: 15
    - Primer Tm: 59 - 61. Optimal: 60. Max Tm difference: 1.5
    - Primer Pair specificity check search mode: user guided
    - Database: Rattus norvegicus (taxid:10116)
    - Exclude uncultured organisms: Check (we do not check exclude predicted Refseq transcripts here as rats have a lot of predicted transcripts, which exist but just not validated)
    - Allow splice variants: Check
    - Max primer pairs to screen: 1000
    - Primer size: 16-24. Opt: 20
    - Primer GC content %: 40-60.
    - Max Poly-X: 3
    - Max self-complementarity: 4
    - Max pair-complementarity: 4
3. Choose the primer pair that spans exons, which give the following result:
    ```
    Primer pair 2
        Sequence (5'->3')	Template strand	Length	Start	Stop	Tm	GC%	Self complementarity	Self 3' complementarity
    Forward primer	CGCTGGTTTCTGGTTTCCTG	Plus	20	307	326	59.41	55.00	2.00	1.00
    Reverse primer	TGGACGATGAATGGGCACC	Minus	19	452	434	60.08	57.89	2.00	2.00
    Product length	146
    Products on intended targets
    >NM_181086.3 Rattus norvegicus TNF receptor superfamily member 12A (Tnfrsf12a), mRNA


    product length = 146
    Forward primer  1    CGCTGGTTTCTGGTTTCCTG  20
    Template        307  ....................  326

    Reverse primer  1    TGGACGATGAATGGGCACC  19
    Template        452  ...................  434
    ```