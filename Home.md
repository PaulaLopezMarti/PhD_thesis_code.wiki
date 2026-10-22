# Epi-multiCOGS

Epi-multiCOGS is an integrative computational framework that combines GWAS summary statistics with epigenetic and chromatin conformation data in order to improve the interpretation of non-coding genetic associations.

It pursues two complementary goals:

1.  Identification of candidate causal variants within GWAS loci.

2.  Prioritization of candidate causal genes in a disease-relevant cellular context.

The framework consists of two sequential analytical stages.
The first stage focuses on variant prioritization through functionally informed multivariate fine-mapping.
Starting from GWAS summary statistics, functional genomic annotations from disease-relevant cell types are incorporated to estimate variant-level prior causal probabilities.
These priors are then integrated into a statistical fine-mapping model to refine association signals and identify a reduced set of candidate causal variants.
The second stage focuses on the biological interpretation of the prioritized variants.
Fine-mapping results are integrated with PCHi-C interactions, promoter annotations and coding sequence information to prioritize the genes most likely affected by candidate causal variants.

The implementation of these analytical steps relies on the integration of well-established computational methods.
On the one hand, functional fine-mapping is performed using [PolyFun](https://github.com/omerwe/polyfun) and [SusieR](https://stephenslab.github.io/susieR/), which are used to estimate the functionally informed prior probabilities and identify candidate candidate causal variants, respectively.

On the other hand, gene prioritization is carried out using the [multiCOGS](https://github.com/FunctionalGeneControl/multiCOGS) algorithm.
Together, these approaches enable the systematic integration of genetic association, epigenetic regulation, and chromatin architecture to infer the molecular mechanisms underlying disease susceptibility.

The computational workflow described here builds on the methods, scripts, and recommendations provided by the developers of PolyFun, SuSiER, and multiCOGS.
The following sections document their implementation in our analysis, including data preparation, parameter settings, quality-control procedures, and the scripts used at each stage.
For further methodological details, please refer to the official documentation and repositories.

------------------------------------------------------------------------

## Software requirements

- [PLINK](https://www.cog-genomics.org/plink/2.0/) (1.9 & 2.0) *#check if all can be done in one version of plink*
- [PolyFun](https://github.com/omerwe/polyfun)
- [multiCOGS](https://github.com/FunctionalGeneControl/multiCOGS)
- R and R packages:
  - [SusieR](https://stephenslab.github.io/susieR/) (0.14.2)
  - [bigsnpr](https://github.com/privefl/bigsnpr): To match SNPs with reference panel
  - [arrow](https://arrow.apache.org/docs/r/): To handle parquet file format
  - [data.table](https://r-datatable.com/)
  - [GenomicRanges](https://doi.org/10.18129/B9.bioc.GenomicRanges)
  - [Rfast](https://doi.org/10.32614/CRAN.package.Rfast)
  - cowplot / patchwork

------------------------------------------------------------------------

## Summary of workflow

1.  Data preparation

2.  Functional fine-mapping

    1.  Compute prior causal probabilities using PolyFUN

        1.  Create your own annotation files

        2.  Compute LD-scores for these annotations

        3.  Match GWAS summary statistics to the reference panel

        4.  Munge summary statistics

        5.  Run PolyFun using an L2-regularized extension of S-LDSC

    2.  Fine-mapping with SusieR

        1.  Extract LD blocks with promising SNPs to perform fine-mapping

        2.  Compute LD matrices from the reference panel

        3.  Conduct diagnostics and fine-mapping with susieR

        4.  Quality control of fine-mapping results

        5.  Create final fine-mapping results

        6.  Benchmarking epigenetic combinations

3.  Gene prioritization with multiCOGS

------------------------------------------------------------------------

## Data requirements

Running epi-multiCOGS requires three types of input data:

- **Functional annotations:** Genomic regions containing the functional annotations used for functional fine-mapping.
  These may include enhancer regions, promoter regions, coding sequences, or other regulatory elements relevant to the cell types of interest.

  Functional annotations must be provided in BED format, with at least three columns: chromosome (chr), start position (start), and end position (end).

- **GWAS summary statistics:** Summary statistics for the set of SNPs included in the analysis.
  The data must include minimum the following information for each SNP:

  - SNP identifier (SNP ID)

  - Chromosome (chr)

  - Base-pair position (BP)

  - P-value (P)

  - Z-score (Z)

    In addition, the GWAS population must be specified, along with the number of cases and controls.

- **Matched-ancestry reference panel:** A genotype reference panel matched to the ancestry of the GWAS population.
  Because the analysis uses GWAS summary statistics rather than individual-level genotype data, a reference panel is required for several steps of the pipeline, including the computation of linkage disequilibrium (LD) matrices.
  It can be downloaded from public resources and processed as described below.
