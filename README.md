# Genomics & Bioinformatics Analysis Portfolio

A coursework portfolio covering the core of a modern genomics workflow: sequence data formats, gene annotation, public genomic databases, NGS alignment and variant calling, ChIP-seq, and RNA-seq. It combines worked examples (Galaxy workflows, R and Unix commands, genome-browser analyses) with concise write-ups of the methods behind them.

**Context:** Academic project completed for *Bioinformatics: Tools for Genome Analysis*, *Johns Hopkins University*, *2024*.

---

## Skills at a Glance

| Category | Tools & Technologies |
|---|---|
| **Workflow platforms** | Galaxy (multi-step reusable workflows) |
| **Read QC & preprocessing** | FastQC, FASTQ Groomer, Trimmomatic |
| **Alignment** | Bowtie2, BWA, HISAT2 |
| **Variant calling & annotation** | FreeBayes, SAMtools, VCFfilter, VCFannotate, ClinVar, dbSNP |
| **ChIP-seq** | MACS2, SICER, input/IgG control design |
| **RNA-seq** | TopHat, HISAT2, Cufflinks, StringTie, Cuffdiff, DESeq2 |
| **Prokaryotic genome annotation** | GLIMMER, ORF Finder, FGENESB, BPROM |
| **Interval & alignment tools** | BEDTools, SAMtools |
| **Genome browsers & databases** | IGV, UCSC Genome Browser & Table Browser, Ensembl, BioMart, ENCODE, TCGA, NCBI (GenBank, SRA) |
| **Programming** | R (Bioconductor `biomaRt`), Unix command line |
| **File formats** | FASTA, FASTQ, SAM/BAM/BAI, BED, WIG/BigWig, VCF, GenBank |

---

## Contents

| # | Topic | What it covers |
|---|---|---|
| 1 | **Understanding Genomic Data** | GenBank feature tables; FASTA, FASTQ, BED (0- vs 1-based coordinates), WIG, SAM/BAM, CIGAR strings, VCF |
| 2 | **Gene Annotation & Prediction** | Prokaryotic vs eukaryotic gene structure; operons, promoters (σ factor, UP element); ORF Finder, FGENESB, GLIMMER, BPROM; expression-based, de novo, content- and signal-sensor prediction methods; Splign, Genomic BLAST, BLAT |
| 3 | **Ensembl & BioMart** | Gene summary pages and filtered data extraction, including programmatic queries in R with `biomaRt` |
| 4 | **UCSC Genome Browser** | Visualizing histone modifications and DNase signal; Table Browser for data export |
| 5 | **Galaxy** | Multi-tool variant-calling workflow; BEDTools and SAMtools operations |
| 6 | **IGV** | Viewing histone marks and DNase hypersensitivity sites in a locally installed browser |
| 7 | **Genetic Variation** | SNPs (synonymous, non-synonymous, non-coding), CNVs from TCGA data in IGV, clinical interpretation with ClinVar |
| 8 | **Human Genome & ENCODE** | CpG islands, transposable elements, ENCODE regulatory tracks |
| 9 | **Non-coding RNA & Conserved Elements** | ncRNA classes, miRNA regulation, ultraconserved elements |
| 10 | **NGS Technologies & Assembly** | 2nd vs 3rd generation sequencing, de novo vs reference-based assembly, aligners |
| 11 | **Variant Calling** | Sources of mismatches (sequencing error, heterozygous/homozygous SNPs, PCR error); end-to-end workflow |
| 12 | **ChIP-seq** | Histone biology, activating vs repressing marks, peak calling, control experiments |
| 13 | **RNA-seq** | cDNA sequencing, splice variants, transcript assembly, differential expression |

---

## Featured Workflows

### Variant calling pipeline (Galaxy)

```
FASTQ → FASTQ Groomer → Trimmomatic → Bowtie2 / BWA / HISAT → SAM→BAM + filtering → FreeBayes → VCF → VCFfilter / VCFannotate
```

Raw paired-end reads are reformatted, quality-trimmed, aligned to a reference, and converted to an annotated VCF. Built once in Galaxy so the full pipeline can be re-run with a single click.

### ChIP-seq analysis

Reads are aligned, peaks are called with **MACS2** or **SICER** (BAM in, BED/WIG out), and results are checked against control experiments (DNA input, IgG, or untagged strain) to separate true enrichment from noise. Peaks are then inspected alongside mapped-read coverage and RefSeq genes in IGV.

### Bacterial gene prediction (GLIMMER)

```bash
# 1. Find long ORFs
glimmer3.02/bin/long-orfs -n -t 1.15 genome.fasta genome.longorfs

# 2. Extract a training set
glimmer3.02/bin/extract -t genome.fasta genome.longorfs > genome.train

# 3. Build the interpolated context model (ICM)
glimmer3.02/bin/build-icm -r genome.icm < genome.train

# 4. Predict genes in the region of interest
glimmer3.02/bin/glimmer3 -o50 -g110 -t30 genome_prt.fasta genome.icm genome_glimmer
```

### Programmatic Ensembl queries (R)

```r
library("biomaRt")
ensembl <- useMart("ensembl", dataset = "hsapiens_gene_ensembl")
val <- c("603218", "604802", "143100", "606438", "607136")

getBM(
  attributes = c("entrezgene_id", "hgnc_symbol", "ensembl_gene_id"),
  filters    = "mim_morbid_accession",
  values     = val,
  mart       = ensembl
)
```

Maps OMIM disease accessions to Entrez IDs, gene symbols, and Ensembl gene IDs (e.g., *HTT*, *PRNP*, *JPH3*, *TBP*).

---
