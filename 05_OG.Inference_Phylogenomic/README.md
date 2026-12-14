# 05_OG.Inference_Phylogenomic

## Theoretical Background: Orthology Inference

* **Orthologs vs. Paralogs:**
  * **Orthologs** are homologous genes in different species that diverged from a single ancestral gene via a **speciation event** (Ortholog Conjecture: orthologs tend to retain equivalent biological functions across species).
  * **Paralogs** are homologous genes that originated via a **gene duplication event** within a genome (and can subsequently diverge in function).
* **Orthogroups & Limitations:**
  * **OrthoFinder** performs all-vs-all sequence similarity searches (DIAMOND/BLAST) across proteomes and clusters homologous sequences into **orthogroups** (sets of genes descended from a single gene in the last common ancestor of the analyzed species).
  * Because orthogroups frequently contain both orthologs and **in-paralogs** (duplications occurring after speciation), downstream tree-pruning/cleaning steps (such as `DISCO`) are required before phylogenomic species-tree reconstruction.
  * Automated orthology inference on whole proteomes (thousands of genes per species) always represents a **computational approximation**.


## 00_orthofinder: Running OrthoFinder

Create the working directory `05_OG.Inference_Phylogenomic/`, activate the `orthofinder` environment, and run **OrthoFinder** on our cleaned `02_proteoms/` directory (which must contain **only** the final `.faa` proteome files, one per species):

```bash
cd ~/Lab_Gen_Comparata
mkdir 05_OG.Inference_Phylogenomic
cd 05_OG.Inference_Phylogenomic/

conda activate orthofinder
orthofinder -f ../00_data/02_proteoms/ -t 10 -a 10 -o ./00_orthofinder
```
### Parameters
- `-f ../00_data/02_proteoms/`: Input directory containing all cleaned species proteomes (.faa).
- `-t 10`: Number of CPU
- `-a 10`: Number of CPU threads allocated to OrthoFinder's internal downstream analyses (gene trees, orthogroup inference).
- `-o ./00_orthofinder`: Writes results into `./00_orthofinder` inside the current directory instead of the default location inside the input folder.

## 
