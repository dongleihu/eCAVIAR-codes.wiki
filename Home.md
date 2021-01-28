Welcome to the eCAVIAR-codes wiki!

This repository contains R scripts which prepare for input files for [eCAVIAR](http://zarlab.cs.ucla.edu/tag/ecaviar/) and also summarize results.  Two studies are involved: TCGA and GTEx.  GWAS results are from TCGA.  eQTL results are from GTEx.

Run R scripts in this order.
1. r_match_2studies.txt
2. r_cor.txt
3. r_summarize_eCAVIAR.txt

Description of each R script.
1. r_match_2studies.txt


   There are 4 input files:

   - A list of eQTL result files from GTEx.  Each eQTL file has these columns.

     "gene_id"   "variant_id"   "tss_distance"   "ma_samples"   "ma_count"   "maf"   "pval_nominal"   "slope"   "slope_se"

   - A file of index SNPs. It has the following 9 columns.

     "rsid"   "CHR"   "Base-pair position in build 38"   "Base-pair position in build 37"   "SNP id in GTEx"   "SNP id in TCGA genotype data"   "SNP id in TCGA GWAS"   "loci index"   "Phenotype"




