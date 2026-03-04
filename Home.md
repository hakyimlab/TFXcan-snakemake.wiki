Welcome to the TFXcan-snakemake wiki!

Here, I detail the motivation behind TFXcan, internal engines, processes, and how to use the software.

### How does TFXcan run?

TFXcan tests if the GWAS significant SNPs are disrupting TF binding. 

Below is a flowchart. 

```mermaid
flowchart TD;
    A[GWAS sumstat]--Processing-->B[Processed GWAS sumstat];
    D[(Reference Genotypes)]--Match alleles-->B[Processed GWAS sumstat];
    B[Processed GWAS sumstat]--Select SNPs to test-->C[Selected SNPs];
    C[Selected SNPs] & D[(Reference Genotypes)] & F[(Enformer)] --Predict TF binding-->E[Predicted epigenomes in reference population];
    E[Predicted epigenomes in reference population] & K[(Enpact TF binding predictor)] ----> G[Predicted TF binding];
    G[Predicted TF binding] & D[(Reference Genotypes)] ----> H[SNP-predictors of TF binding];
    B[Processed GWAS sumstat] & H[SNP-predictors of TF binding] ----> J[TFXcan association results];
```

Pretty complicated!

The final result of TFXcan is the association between the transcription factor and the GWAS trait. 
