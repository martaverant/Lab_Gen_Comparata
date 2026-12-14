# 00_data: Comparative Genomics Dataset Collection
To perform comparative genomics analyses with our annotated *Anopheles stephensi* genome, we selected 4–5 already annotated Diptera species from **NCBI Datasets** and recorded their accession numbers, species names, and 6-letter IDs in a tab-separated file (`diptera_dataset.tsv`).

> **Note:** Only `README.md` and `diptera_dataset.tsv` are stored on GitHub. The downloaded genome FASTA files (`00_genome/*.fna`), annotation files (`01_gff/*.gff`), and `.zip` archives remain on the university server due to file size limits.


## Setup and Download Workflow

Create the `00_data` directory at the root of the repository, create `diptera_dataset.tsv` (columns separated by **tabs**: `Accession_Number`, `Species_Name`, `ID`), and run Mirko's `download_dataset.sh` script inside the `sequence` environment:

```bash
mkdir -p ~/Lab_Gen_Comparata/00_data
cd ~/Lab_Gen_Comparata/00_data

# Create the tab-separated species table and verify correct structure
nano diptera_dataset.tsv
cat diptera_dataset.tsv

# Link the download script and download genomes + GFF3 annotations
ln -s /home/PERSONALE/mirko.martini3/Lab_CompGeno/00_practice/99_scripts/download_dataset.sh .
conda activate sequence
bash download_dataset.sh diptera_dataset.tsv
```

### Script download_dataset.sh
```bash
#!/bin/bash

# This script downloads genomes and relative GFF3 files from NCBI Datasets, creating ready-to-use folders

AN2name=$1

mkdir 00_genome
mkdir 01_gff

while IFS=$'\t' read -r AN sname ID; do
        echo $AN
        # Download genome (.fna) and annotation (.gff) using the accession number
        datasets download genome accession "$AN" --filename "$ID".zip --include genome,gff3
        # Unzip into a temporary folder named after the 6-letter ID
        unzip "$ID".zip -d "$ID"
        # Move and rename the files of interest into 00_genome/ and 01_gff/
        mv "$ID"/ncbi_dataset/data/"$AN"/*.fna 00_genome/"$ID".fna
        mv "$ID"/ncbi_dataset/data/"$AN"/*.gff 01_gff/"$ID".gff
        # Remove the temporary unzipped folder
        rm -r "$ID"/
done < "$AN2name"
```

#### How it works

- Creates two clean output directories: 
- 00_genome/ (containing $ID.fna) and 01_gff/ (containing $ID.gff).
- Reads diptera_dataset.tsv line by line (while IFS=$'\t' read -r AN sname ID).
- Uses ncbi-datasets (datasets download genome accession "$AN" --include genome,gff3) to download only the genome assembly and GFF3 annotation, unzips them, renames both files with the 6-letter species ID, and deletes the temporary unzipped directory.


## Post-Download Processing: File Verification & Longest Isoform Filtering

### Verify Downloaded Files (ll)
Before running downstream analyses, check that none of the downloaded genome (.fna) or annotation (.gff) files are empty by inspecting the 5th column (file size) in ll:
```bash
ll 00_genome/ 01_gff/
```
(Note: Our own Anopheles stephensi (Anoste) genome and final annotation are added after.)

## Filter GFF3 Annotations for the Longest Isoform per Gene (AGAT)

Reference GFF3 annotations often contain multiple splice variants (isoforms) per gene. To avoid counting isoforms as separate genes during orthogroup inference, we filter every .gff file in 01_gff/ using a for loop (see 00_Bash 7.) and agat_sp_keep_longest_isoform.pl (GAAS environment) to retain only the longest isoform per gene (which typically carries the most exon information):
```bash
cd 01_gff/
conda activate GAAS

for gff in *; do agat_sp_keep_longest_isoform.pl --gff "$gff" -o ${gff/.gff/_longest.gff}; done
```

## Protein Extraction and Header Standardization

After filtering the reference GFF3 files to retain the longest isoform per gene (`*_longest.gff`), we extract and translate the coding sequences into protein FASTA files (`.faa`) inside `02_proteoms/` using `agat_sp_extract_sequences.pl` (`GAAS` environment):

```bash
cd ~/Lab_Gen_Comparata/00_data
mkdir 02_proteoms
cd 01_gff/

# Preview the command first with echo before running it for real
for gff in *_longest.gff; do echo agat_sp_extract_sequences.pl -g "$gff" -f ../00_genome/${gff/_longest.gff/.fna} -t cds -p --cfs --output ../02_proteoms/${gff/_longest.gff/.faa}; done

# Run extraction and protein translation
for gff in *_longest.gff; do agat_sp_extract_sequences.pl -g "$gff" -f ../00_genome/${gff/_longest.gff/.fna} -t cds -p --cfs --output ../02_proteoms/${gff/_longest.gff/.faa}; done
```
### Parameters
- -t cds : Specifies the feature type (cds, coding sequence) to extract.
- -p : Translates nucleotide sequences into proteins.
- --cfs : Removes trailing stop codons (*) from protein sequences so they do not cause downstream issues.
- echo test : Printing the full command before executing lets you verify paths and filename replacements safely first.

### Inspect & Standardize FASTA Headers
Before running orthology inference, check file sizes (ll) and inspect the FASTA headers (head -n1 *) in 02_proteoms/ (if not already done copy Anoste.faa in the folder):

```bash
cd ~/Lab_Gen_Comparata/04_GenomeAnnotation/annotations
cp maker2_annotation.proteins.fasta ../../00_data/02_proteoms/Anoste.faa
cd ~/Lab_Gen_Comparata/00_data/02_proteoms
ll
head -n1 *
```

Because reference GFF3/FASTA headers vary across NCBI species—and our own Anopheles stephensi (Anoste) annotation from 04_GenomeAnnotation has a different header structure—we standardize headers to a uniform format (>SpeciesID|ProteinID):

### 1. Test regex replacement on a single header line using process substitution <(...):

```bash
sed -E 's/>rna-.[^ ]+ gene=gene-.[^ ]+ name=(.[^ ]+) .+$/>Zeucuc|\1/' <(grep ">" Zeucuc.faa) | head
```

### 2. Apply header standardization to all reference proteomes (excluding Anoste):

```bash
mv Anoste.faa ..
for geno in *; do sed -E "s/>rna-.[^ ]+ gene=gene-.[^ ]+ name=(.[^ ]+) .+$/>${geno/.faa/}\|\1/" "$geno" > ${geno/.faa/_renamed.faa}; done
```

### 3. Format headers for Anoste (from our own MAKER annotation) using awk: RICONTROLLARE!!!!!

```bash
cd ~/Lab_Gen_Comparata/00_data/02_proteoms
awk '/^>/ {printf ">Anoste|protein%d\n", ++count; next} {print}' ../Anoste.faa > Anoste_renamed.faa

# 14/12/2026
MANCA QUALCOSA
 head -n1 *renamed.faa
 less Drosuz_renamed.faa
 mkdir rename
 mv *renamed* rename/
rm *.faa
  mv rename/* .
 rm -r rename/
 for i in *; do mv $i ${i/_renamed/}; done
 bash pseudogene_find_eliminate.sh
 grep '*' Aedaeg
 rm -r raw_proteomes/
 rm pseudogene_find_eliminate.sh
 cd ../../
mkdir 05_OG.Inference_Phylogenomic
 cd 05_OG.Inference_Phylogenomic/
conda activate orthofinder
 orthofinder -f ../00_data/02_proteoms/ -t 10 -a 10 -o ./00_orthofinder

  ```

## Pseudogene Filtering (pseudogene_find_eliminate.sh)
To identify and remove sequences containing internal stop codons (*) / potential pseudogenes, we look at Mirko's script `pseudogene_find_eliminate.sh` :

```bash
#!/bin/bash/

# list each plausible pseudogene present.

mkdir raw_proteomes
mv *.faa raw_proteomes/

#make proteome one line
cd raw_proteomes
for proteome in *.faa; do
        awk '{if(NR==1) {print $0} else {if($0 ~ /^>/) {print "\n"$0} else {printf $0}}}' "$proteome" > ../${proteome/.faa}".faa"
done
cd ..

#Extract all pseudogene names
mkdir 00_pseudogene_name

for proteome in *.faa; do
        species=$(basename -s .faa "$proteome")
        grep -B1 '*' "$proteome" | grep ">" >> 00_pseudogene_name/"$species"_pseudogenes_name.txt
done

#removes sequences identified as pseudogenes

for pseudo_file in 00_pseudogene_name/*_pseudogenes_name.txt; do
        species=$(basename -s _pseudogenes_name.txt "$pseudo_file")
        while IFS=$'\t' read -r header; do
                sed -i "/${header}/{N;d;}" "$species".faa # N option loads the next line found after the pattern and put it into pattern space too; d delete the pattern space
        done < "$pseudo_file"
done

mv 00_pseudogene_name ../00_genome
```

Link the script and start it: 
```bash
ln -s /home/PERSONALE/mirko.martini3/Lab_CompGeno/00_practice/99_scripts/pseudogene_find_eliminate.sh .
bash pseudogene_find_eliminate.sh
```


non funziona il server
il prof fa un riassunto delli geni ortologhi e paraloghi 
confrontazione
cincettura dei ortologhi: tendono di avere la stessa funzione
ricerca della ortologia 

orthofinder (software per cercarli) 
cerca sequenze simili, crea dei orthogruppi ma anche con paraloghi per questo ripulire
sono sempre approssimazioni 


rm -r raw_proteomes
rm pseudogene_find_eliminate.sh
rm -r ../00_genome/00_pseudogene_name
mv 00_pseudogene_name ../00_genome/
conda activate orthofinder

orthofinder -f ../00_data/02_proteoms -t 10 -a 10 -o ./00_orthofinder



 












