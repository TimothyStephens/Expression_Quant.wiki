# Run test examples

A full breakdown of how to run the workflow using full example datasets.



## 1. Install workflow

Pull workflow from GitHub.
```bash
git clone https://github.com/TimothyStephens/Expression_Quant.git
cd Expression_Quant
```

Setup conda environment
```bash
conda env create -f environment.yaml
conda activate Expression_Quant
```



## 1. Expression_Quant.py Snakemake Workflow

Now that the workflow has been installed we can download the test config and sample files.
These run files are for analysis of samples from Timothy G Stephens, Emma L Strand, Hollie M Putnam, Debashish Bhattacharya, Ploidy Variation and Its Implications for Reproduction and Population Dynamics in Two Sympatric Hawaiian Coral Species, Genome Biology and Evolution, Volume 15, Issue 8, August 2023, evad149, https://doi.org/10.1093/gbe/evad149
```bash
cd config/
wget https://github.com/TimothyStephens/Expression_Quant/wiki/tests/samples.tsv
wget https://github.com/TimothyStephens/Expression_Quant/wiki/tests/config.yaml
wget https://github.com/TimothyStephens/Expression_Quant/wiki/tests/Pocillopora_acuta_KBHIv2.salmon_ref.fa.gz
cd ../
```

Run expression quantification analyses workflow. This command will download, trim, quantify, and combine all the RNA-seq samples listed in the `samples.tsv` file that we just downloaded.
```bash
./Expression_Quant.py --configfile config/config.yaml
```

Once the workflow has finished running it will produce a report file (`results/Pocillopora_acuta_KBHIv2/report.zip`) that can be unzipped and viewed in a browser to check the performance of each sample through the workflow.
The final mapping results will be in `results/Pocillopora_acuta_KBHIv2/mapping/`
Users can either chose to analyze the `salmon.numreads.tsv` or `salmon.tpm.tsv` files using their own downstream analysis scripts OR use the provided analysis scripts (see below).



## 2. Expression analysis

If you are starting at this stage, download the test files.
```bash
cd scripts/
wget https://github.com/TimothyStephens/Expression_Quant/wiki/tests/Pocillopora_acuta_KBHIv2.pep.GOs.tsv.gz
wget https://github.com/TimothyStephens/Expression_Quant/wiki/tests/samples.tsv
wget https://github.com/TimothyStephens/Expression_Quant/wiki/tests/salmon.numreads.tsv
```
The `samples.tsv` and `salmon.numreads.tsv` files can be substituted for those produced/used by the previous step if desired.
```bash
cp ../results/Pocillopora_acuta_KBHIv2/mapping/salmon.numreads.tsv ../config/samples.tsv .
```



### DGE

Run Differential Gene Expression analysis using the Rmarkdown scripts provided in `scripts/` (where we just downloaded the files too).
Each script contains quite a bit of detail concerting the purpose of each command, so hopefully the are self explanitory.
Simply open them in order (1a, 1b, then 1c) using Rstudio to perform the analysis, adjusting the parts labeled in <span style="color:red">RED</span> when required.

Overview of analysis scripts and the files parsed between them.
```mermaid
flowchart TD
    A1[samples.tsv]         -- input --> C1{1a-DGE.Rmd}
    B1[salmon.numreads.tsv] -- input --> C1
    C1 -- output --> D1[salmon.numreads.DGE_results.tsv]
    C1 -- output --> E1[salmon.numreads.DGE_samples.tsv]
    E1 -- input  --> G1{1b-GO_Term_Enrichment.Rmd}
    F1[GOs_KOs.tsv.gz] -- input  --> G1
    G1 -- output --> H1[salmon.numreads.DGE_results.GOsig.tsv]
    G1 -- output --> I1[salmon.numreads.DGE_results.KEGGsig.tsv]
    H1 -- input  --> J1{1c-GO_Semantic_Similarity.Rmd}
```

You can see examples of each rendered markdown file from:
```bash
wget https://github.com/TimothyStephens/Expression_Quant/wiki/examples/1a-DGE.html
wget https://github.com/TimothyStephens/Expression_Quant/wiki/examples/1b-GO_Term_Enrichment.html
wget https://github.com/TimothyStephens/Expression_Quant/wiki/examples/1c-GO_Semantic_Similarity.html
```



### WGCNA

Run WGCNA analysis using the Rmarkdown scripts provided in `scripts/` (where we just downloaded the files too).
The DGE and WGCNA analysis scripts can be run in parallel, or run one without the other. The use the same input files but are not dependent on each others results.
Each script contains quite a bit of detail concerting the purpose of each command, so hopefully the are self explanitory.
Simply open them in order (2a, 2b, then 2c) using Rstudio to perform the analysis, adjusting the parts labeled in <span style="color:red">RED</span> when required.

Overview of analysis scripts and the files parsed between them.
```mermaid
flowchart TD
    A1[samples.tsv]         -- input --> C1{2a-WGCNA.Rmd}
    B1[salmon.numreads.tsv] -- input --> C1
    C1 -- output --> D1[salmon.numreads.WGCNA_results.tsv]
    C1 -- output --> E1[salmon.numreads.WGCNA_samples.tsv]
    E1 -- input  --> G1{2b-GO_Term_Enrichment.Rmd}
    F1[GOs_KOs.tsv.gz] -- input  --> G1
    G1 -- output --> H1[salmon.numreads.WGCNA_results.GOsig.tsv]
    G1 -- output --> I1[salmon.numreads.WGCNA_results.KEGGsig.tsv]
    H1 -- input  --> J1{2c-GO_Semantic_Similarity.Rmd}
```

You can see examples of each rendered markdown file from:
```bash
wget https://github.com/TimothyStephens/Expression_Quant/wiki/examples/2a-WGCNA.html
wget https://github.com/TimothyStephens/Expression_Quant/wiki/examples/2b-GO_Term_Enrichment.html
wget https://github.com/TimothyStephens/Expression_Quant/wiki/examples/2c-GO_Semantic_Similarity.html
```




