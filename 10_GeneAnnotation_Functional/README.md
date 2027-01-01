# 10_GeneAnnotation_Functional

## 1. Extract Representative Longest Protein per Orthogroup

To build a manageable, representative dataset for downstream functional annotation and inter-orthogroup variability analyses (~10,000 orthogroups in `02_disco_OG/`), we run the instructor's `longest` script, which selects only the **longest protein sequence** from each orthogroup.

### Step 1: Navigate to the Orthogroups Folder

```bash
cd ~/Lab_Gen_Comparata/05_OG.Inference_Phylogenomic/02_disco_OG
ls | wc -l
```

### Step 2: Run the `longest` Script

Execute the script provided in class using `bash` (replace `<path_to_longest_script>` with the exact path shared by the instructor):

```bash
bash /home/PERSONALE/mirko.martini3/Lab_CompGeno/00_practice/99_scripts/longest_protein_OG.sh
```

This generates the output file: **`longest_protein_OGs.txt`** (containing 1 representative sequence per orthogroup — the longest).

### Step 3: Get the Absolute Path & Share with the Instructor

Print the full absolute path (starting with `/home/PERSONALE/...` or your home directory) and send it via private message on **Teams** to **Mirko**:

```bash
realpath longest_protein_OGs.txt
```

*(Terminal tip: To scroll up and read previous output inside a `screen`/`tmux` session, press `Ctrl+A` followed by `[`.)*

---

## 2. Overview of Functional Annotation Approaches

Raw bioinformatic results alone do not carry biological meaning until linked to functional annotations. Main strategies introduced in class:

* **Sequence similarity search (`BLAST` / `DIAMOND`):**
  * Search our protein sequences against NCBI databases (`Nr`, `Nt`) and **Swiss-Prot** (curated protein database).
  * Finding similar annotated sequences helps assign putative gene names, biological functions, ecotypes, or phenotypes.
* **`InterProScan`:**
  * Searches for sequence similarities and conserved **protein domains**.
  * Classifies proteins into gene families based on domain architecture.
* **GO-term & Enrichment Analysis (Gene Ontology):**
  * Groups genes by standardized biological function ontologies.
  * Compares a significant subset of proteins against the **entire proteome** background to test whether specific GO terms (biological functions) are statistically **enriched**.
