# GWAS-Pipeline

## Overview

This project demonstrates a Genome-Wide Association Study (GWAS) workflow using chromosome 22 genotype data from the 1000 Genomes Project. The analysis uses PLINK 2.0 and Python to perform genotype data preparation, quality control, population structure analysis, phenotype simulation, and association testing. A simulated quantitative phenotype (blood pressure) is used to explore the GWAS workflow and understand the identification of statistically associated genetic variants.

## Dataset

**Source:** 1000 Genomes Project

- Chromosome: 22
- Input format: VCF
- Population information: 1000 Genomes population panel
- Selected individuals: 196
- Initial variants: 494,328
  
"https://42basepairs.com/download/s3/1000genomes/release/20110521/ALL.chr22.phase1_release_v3.20101123.snps_indels_svs.genotypes.vcf.gz"
"https://42basepairs.com/download/s3/1000genomes/release/20110521/ALL.chr22.phase1_release_v3.20101123.snps_indels_svs.genotypes.vcf.gz.tbi" 
"https://42basepairs.com/download/s3/1000genomes/release/20110521/phase1_integrated_calls.20101123.ALL.panel"

## Workflow

1. **Data Preparation:** VCF processing and sample selection using PLINK 2.0.
2. **Quality Control:** Apply genotype-level and variant-level filtering:
    - Individual missingness (--mind 0.05)
    - Variant missingness (--geno 0.05)
    - Minor allele frequency (--maf 0.01)
    After QC, 185,309 variants were retained
3. **Population Structure:** PCA and extraction of population covariates.
4. **Phenotype Simulation:** Generate synthetic blood pressure data with a causal variant.
5. **GWAS Analysis:** Perform unadjusted and covariate-adjusted association testing.
6. **Statistical Evaluation:** Bonferroni correction, Manhattan and QQ plots, and genomic inflation assessment.

## Tools and Technologies

- Python (Pandas, NumPy, Matplotlib, Scikit-learn )

## Key Findings

- Successfully extracted 196 individuals from the original dataset.
- Retained 185,309 variants after genotype quality control.
- Performed PCA to obtain population structure covariates.
- Identified the simulated causal variant among the associated variants.
- Observed a genomic inflation factor (lambda) of approximately 1.194 in the covariate-adjusted analysis.

## Limitations

- The phenotype is simulated rather than obtained from real clinical measurements.
- The analysis is restricted to chromosome 22.
- The selected sample size is relatively small for a GWAS.
- Association results demonstrate the workflow and should not be interpreted as biological evidence of real blood pressure associations.

## Conclusion

This project provides practical experience in genotype data processing, quality control, population structure analysis, and statistical association testing. It demonstrates the application of PLINK 2.0 and Python in a GWAS workflow.

##  Collab Notebook
https://colab.research.google.com/drive/1em-RwN_K_2eSqZQQ-kvaBwL-N2hh1vCG?usp=sharinghttps://colab.research.google.com/drive/1em-RwN_K_2eSqZQQ-kvaBwL-N2hh1vCG?usp=sharing

