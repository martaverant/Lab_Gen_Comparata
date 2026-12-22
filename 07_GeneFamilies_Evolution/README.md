# 07_GeneFamilies_Evolution

## 1. Prepare Gene Family Count Table for `CAFE v5` (21/12/2026)

While `IQ-TREE` ran in the background, we prepared the gene count input matrix required by **CAFE v5** using OrthoFinder's `Orthogroups.GeneCount.tsv` (located in `05_OG.Inference_Phylogenomic/00_orthofinder/Results_Dec14/Orthogroups/`). Each row represents an orthogroup (gene family), and each column gives the number of sequences per species.

### Step 1: Navigate to OrthoFinder Output & Inspect the Table

```bash
mkdir 07_GeneFamilies_Evolution
cd ~/Lab_Gen_Comparata/05_OG.Inference_Phylogenomic/00_orthofinder/Results_Dec14/Orthogroups

# Inspect the full file interactively (press 'q' to exit)
less Orthogroups.GeneCount.tsv

# Preview the first 10 lines
head Orthogroups.GeneCount.tsv
```

### Step 2: Select the Relevant Columns & Format the Leading Column

If you have 6 species (`Aedalb`, `Anoalb`, `Anofun`, `Anoste`, `Culqui`, `Lutlon`), you need **7 columns** (Orthogroup ID + 6 species counts; excluding the trailing `Total` column).

*Test first with `head` before writing to a file:*

```bash
# Initial awk idea (if columns need manual selection)
awk '{print $1,$2,$3,$4,$5,$6,$7}' Orthogroups.GeneCount.tsv | head

# Final command used in class: select columns 1–7 with cut
cut -f1,2,3,4,5,6,7 Orthogroups.GeneCount.tsv | head

# If a leading placeholder 'NONE' column is present and needs removing:
cut -f1,2,3,4,5,6,7 Orthogroups.GeneCount.tsv | sed -E 's/^NONE\t//' | head
```

*(Note: Alternatively, `CAFE v5` expects a first placeholder description column, which can be prepended with `sed 's/^/NONE\t/g'` followed by `cut -f1-8` so that column 1 = `NONE`, column 2 = `Orthogroup`, and columns 3–8 = species counts.)*

### Step 3: Save the Cleaned Table

Redirect the formatted output into `family_count.tsv` inside `05_OG.Inference_Phylogenomic/`:

```bash
cut -f1,2,3,4,5,6,7 Orthogroups.GeneCount.tsv | sed -E 's/^NONE\t//' > ../../../family_count.tsv

# Verify the saved file
head ../../../family_count.tsv
```

### Step 4: Create `07_GeneFamilies_Evolution/` and Move the Table

```bash
cd ~/Lab_Gen_Comparata
mkdir -p 07_GeneFamilies_Evolution

# Move family_count.tsv into the new directory
mv 05_OG.Inference_Phylogenomic/family_count.tsv 07_GeneFamilies_Evolution/

# Verify it is in place
ls -lh 07_GeneFamilies_Evolution/
```

## 2. Theory & Workflow for `CAFE v5` (22/12/2026)

### Biological & Statistical Background

**CAFE v5** analyzes the **expansion and contraction of gene families** across a phylogeny using a **birth–death model**:
* **Birth:** Gene duplication creating a paralog.
* **Death:** Pseudogenization / gene loss.
* **Scope restriction:** Only valid for gene families following birth–death dynamics — **not** suitable for transposable elements.

### Required Inputs
1. **Gene count table:** `family_count.tsv` (prepared above).
2. **Ultrametric TimeTree:** Newick format (`time_tree.nwk`, exported from iTOL once `06_DivergenceTime_Estimation` is complete).

### Basic Command Syntax & Error Model

First, link the TimeTree into `07_GeneFamilies_Evolution/` and generate an **error model** (`-e`) to account for inherent assembly/annotation errors:

```bash
cd ~/Lab_Gen_Comparata/07_GeneFamilies_Evolution

# Link the ultrametric tree once ready
ln -s ../06_DivergenceTime_Estimation/time_tree.timetree.nwk time_tree.nwk

# Run CAFE v5 to build the error model
cafe5 -i family_count.tsv -t time_tree.nwk -o error_model -e
```

#### Key Parameters & Modes
* `-i <table.tsv>`: Input gene family count table.
* `-t <tree.nwk>`: Input ultrametric TimeTree in Newick format.
* `-o <prefix>`: Output directory/prefix name.
* `-e`: Forces generation of an **error model** (and later `-eBase_error_model.txt` supplies it to subsequent runs).
* **Multiple $\lambda$ (lambda):** Defines how many distinct birth–death rates are estimated across the tree (e.g., `lambda = 2` if two species are hypothesized to evolve differently from the rest). Supplied with a hypothesis tree via the **`-y`** option.
* **$\gamma$ (gamma), $\alpha$ (alpha), and $\varepsilon$ (epsilon):**
  * **$\gamma$:** Parameterizes rate variability across gene families (some families evolve differently from others).
  * **$\alpha$:** When $\gamma > 1$, describes the shape of the gamma distribution (default; determines balance between dynamic and static families).
  * **$\varepsilon$:** Estimates the proportion of strictly static (non-changing) gene families.

### Convergence & Model Selection
* **Convergence via technical replicates:** Because CAFE is **probabilistic** (not deterministic), each run can yield slightly different values. Multiple **parallel replicate runs** with identical parameters must be performed to confirm convergence on the same result (e.g., comparing `lnL`, `Lambda`, `Epsilon`, and `Alpha`).
* **Likelihood Ratio Test (LRT):** Tests whether adding extra parameters significantly improves model fit over a simpler model ($H_0$: equal evolutionary rates).





### 3. `10_GeneAnnotation_Functional/README.md`

# 10_GeneAnnotation_Functional

## 1. Extract Representative Longest Protein per Orthogroup (22/12/2026)

To build a manageable, representative dataset for downstream functional annotation and inter-orthogroup variability analyses (~10,000 orthogroups in `02_disco_OG/`), we run the instructor's `longest` script, which selects only the **longest protein sequence** from each orthogroup.

### Step 1: Navigate to the Orthogroups Folder

```bash
cd ~/Lab_Gen_Comparata/05_OG.Inference_Phylogenomic/02_disco_OG
ls | wc -l
```

### Step 2: Run the `longest` Script

Execute the script provided in class using `bash` (replace `<path_to_longest_script>` with the exact path shared by the instructor):

```bash
bash <path_to_longest_script>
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
