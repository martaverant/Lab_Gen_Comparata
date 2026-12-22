# 06_DivergenceTime_Estimation
## Preparing Calibration Points Using `TimeTree`
To convert the phylogenetic `species_tree` into an ultrametric **TimeTree** (where branch lengths are proportional to evolutionary time), we need secondary divergence time calibration points.

Two main calibration strategies exist:
* **Tip dating** (e.g., for fast-evolving viral trees where sampling dates are known).
* **Internal node calibration** (using fossil records or published literature estimates).

### Step 1: Create the Working Directory & Navigate to the Dataset Table

Create the `06_DivergenceTime_Estimation/` folder inside `Lab_Gen_Comparata` and move to the folder containing the species dataset table (`diptera_dataset.tsv` in `00_data/03_dataset/`):

```bash
# Create the directory for divergence time estimation
mkdir 06_DivergenceTime_Estimation

# Navigate to the dataset table
cd ~/Lab_Gen_Comparata/00_data
ls
```

### Step 2: Extract the Formatted Species List

From `diptera_dataset.tsv`, extract the **2nd column** (scientific species names) and replace underscores (`_`) with spaces so that `timetree.org` can recognize the taxon names:

```bash
# Extract column 2 and replace underscores with spaces
cut -f2 diptera_dataset.tsv | sed 's/_/ /g'
```

*(Note: If the species list were too long to copy directly from the terminal, you would transfer the generated file from the server to your local computer using `scp`.)*

### Step 3: Save the Species List as a `.txt` File

1. Copy the printed species names (one species per line).
2. Paste them into any plain text editor on your computer and add Anopheles stephensi. 
3. Save the file as a plain `.txt` file (e.g., `species_list.txt`).

### Step 4: Upload to `timetree.org` & Inspect the Consensus Tree

1. Open **`https://timetree.org/`** in your browser.
2. Scroll to the bottom and use the **Upload** option to upload your `.txt` species list.
3. TimeTree searches the published literature and generates a small consensus timetree for your species.
4. **Important quality check:** If TimeTree cannot find an exact species in its database, it automatically substitutes a closely related species and marks it with an asterisk (**`*`**).
   * **Do not use any calibration point involving a `*`-marked species.**

### Step 5: Create `calibration.txt`

Create the calibration file inside `06_DivergenceTime_Estimation/` (an example format is provided in Mirko's `00_practice/` folder):

```bash
cd ~/Lab_Gen_Comparata/06_DivergenceTime_Estimation
nano calibration.txt
```

Format each valid internal node on its own line:

```text
taxon1,taxon2	estimated_time
```

- **Node definition (column 1):** List the species defining the node separated by commas (`,`), in the order they appear in the tree.
- **Delimiter:** Separate the node definition from the time value with a **tab** (`\t`).
- **Divergence time (column 2):** Enter the **Estimated Time** (or adjusted time) reported by TimeTree.
- Include all available nodes **except** those involving `*`-marked substitute species.

Verify the file structure:

```bash
cat calibration.txt
```

### Step 6: Next Step — Calibrate the `species_tree` (once `IQ-TREE` finishes)

Once the `species_tree` reconstruction in `05_OG.Inference_Phylogenomic/` is complete, `IQ-TREE` will calibrate it using `calibration.txt` to produce the final ultrametric TimeTree (reference syntax from course materials):

```bash
# Example command structure (adjust model and outgroup to your run)
iqtree -s species_tree.faa --date calibration.txt --date-tip 0 -o <outgroup> -m <model> -nt auto --prefix time_tree --date-options "-u 1"
```

*(Note: `--date-options "-u 1"` collapses branches shorter than 1 into a polytomy.)*

