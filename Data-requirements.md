# Data requirements

Running epi-multiCOGS requires four types of input data:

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

- **Independent LD blocks**
