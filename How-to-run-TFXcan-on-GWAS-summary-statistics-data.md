TFXcan takes the following mandatory inputs. 
1. GWAS summary statistics file. 
2. Enpact TF-tissue binding predictor weights.
3. Input configuration yaml file.

### GWAS summary statistics file
This is the complete, genome-wide summary statistics from running a GWAS. You can find them on databases like the GWAS catalog. They should be formatted this way.

|chrom|pos|ref|alt|beta|pval|variant_id|rsid|se|zscore
|---|---|---|---|---|---|---|---|---|---|
10|84486995|T|C|-0.3608|0.2027|10_84486995_T_C|rs111455657|0.2833|-1.27356159548182
10|64249655|C|T|-0.0972|0.2887|10_64249655_C_T|rs73304500|0.0916|-1.06113537117904

### Enpact TF-tissue binding predictor weights
These are weights for TF-tissue binding that were training using the [Enpact method](url). You can either use motif+chip weights or chip-only weights. Motif+chip are trained using TF motifs as a background and they are limited to around 206 TFs for which we have motif information for. ChIP-only training expanded these TFs, using random regions as the background.

### Input configuration yaml file.
The input configuration file is a yaml file that gives the TFXcan pipeline all instructions to successfully run TFXcan. The options in these yaml file are listed here [for example](url) and are pretty straightforward. I will, however, clarify some of the potentially confusing ones. 

* personalized_predictions: This should always be set to `True` when running TFXcan. This is because you want to train population-level SNP-predictors eventually. 

* processing: This is the instruction block that processes the GWAS summary statistics file.
  > selection_method: The options here are "topSNPs" or "linkage". topSNPs will simply rank the SNPs by GWAS p values, and select the top `select_n_snps` (another option). linkage will use the ld block information to take the top SNP within each LD block; then will select the top `select_n_snps`. 