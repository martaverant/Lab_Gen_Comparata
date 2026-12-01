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

01/12/2026

~/Lab_Gen_Comparata/00_data$ mkdir 02_proteoms
cd 01_gff/
for gff in *_longest.gff; do agat_sp_extract_sequences.pl -g "$gff" -f ../00_genome/${gff/_longest.gff/.fna} -t cds -p --cfs --output ../02_proteoms/${gff/_longest.gff/.faa}; done

-t: tipo di sequenza
-p: translate in protein
--cfs: asterisco potrebbe fare probleme lo togliamo (che segnala un codone di stop) 
--cis: 
quando non siete sicuri -> con echo: for gff in *_longest.gff; do echo "intero comando prima del done" -> come farebbe e poi lanciare il commando 

ll
head -n1 *
creare un set che uniforma e viene utilizzato su tutte, ma non lo possiamo anche usare su ANOSTE
la riga trasformarla con sed e regegs, un sed non è definitivo, non la sovrascrive è solo un output

sed -E 's/cds/coding_sequence/' Zeucuc.faa | head
modificato: type=coding_sequence
sed -E 's/-/__/g' Zeucuc.faa | head

s: sostitution

## Generalizzazione:
sed vuole un file
file temporaneo common substitution: 
opposto del reindirezzamento
un file fittizio
cerchiamo solo i header (grep ">")

header />rna-. qualunche spazio
e la struttura gene=gene
[^ ] senza 

sed -E 's/>rna-.[^ ]+ gene=gene-.[^ ]+ name=(.[^ ]+) .+$/>Zeucuc\|\1/' <(grep ">" Zeucuc.faa) | head

dobbiamo farlo a ogni specie (ma non su Anoste): 
mv Anoste.faa ..
for geno in *; do sed -E "s/>rna-.[^ ]+ gene=gene-.[^ ]+ name=(.[^ ]+) .+$/>${geno/.faa/}\|\1/" "$geno" > ${geno/.faa/_renamed.faa}; done

for Anoste: perche abbiamo fatto noi la Annotazione
awk '/^>/ {printf ">Anoste|protein%d\n", ++count; next} {print}' Anoste.faa > Anoste_renamed.faa

identificare le sequenze e 
script: questo script elimina tutti le pseudogeni

ln -s /home/PERSONALE/mirko.martini3/Lab_CompGeno/00_practice/99_scripts/pseudogene_find_eliminate.sh
cat pseudogene_find_eliminate.sh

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
                sed -E -i "/${header}/{N;d;}" "$species".faa # N option loads the next line found after the pattern and put it into pattern space too; d delete the pattern space
        done < "$pseudo_file"
done

mv 00_pseudogene_name ../00_genome


serve per rinominare i file renamed (con header giusti) sovrascrivere con i file senza renamed: 
for i in *_renamed.faa; do mv $i ${i/_renamed/}; done

-i: sovvrascrivere il file di output

##per lanciare il script: 
bash pseudogene_find_eliminate.sh

non funziona il script!
guardiamo la prossima volta 



 












