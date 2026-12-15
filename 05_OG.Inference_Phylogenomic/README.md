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

15/12/2027
## Paralog filtering
compute phylogenetic tree-based orthology inference.
```bash
conda activate tree
mkdir 01_DISCO
while IFS=' ' read -r OG tree; do python3 /home/PERSONALE/mirko.martini3/Lab_CompGeno/00_practice/99_scripts/disco.py -i <(echo "$tree") -o ../../../01_DISCO/${OG/:/}.nwk -d "|" -m 4 --remove_in_paralogs --keep-labels --verbose >> ../../../01_DISCO/disco.log; done < <(sed -E 's/[A-Z][a-z]{5}_//g; s/\)n[0-9]*+/\)/g' Resolved_Gene_Trees.txt)

```
absolute path usiamo direttamente la posizione dello script
while crea un ciclo (loop), input è dato alla fine del commando, 
che cosa fa? IFS, ' ' spazio 
OG due variabili e tree
esegui lo script di disco, -i input, -o output nella cartella disco, chiamando OG . nwk (per alberi filogenetici) -d informare il nostro script la pipe quale sequenza, tagliare l'albero autonomo, alberi singoli gruppi di ortologia 
verbose ?
(SCHEISE HABE ES GELòscht Resolved_Gene_Trees.txt) ich muss das orthofinder wieder machen (oder keine ahnung vielleicht auch nicht; ich habe es gelòscht, weil das while Kommando mir Fehler gegeben hat. verstehe nicht genau warum, vielleicht soll ich ab orthofinder nochmal machen 

ci da tantissime file 
sigole gen tree per poi unire 
non tutti gli ortogruppi sono sopravissuti
so we have to rebuild them after pruning. To do this, we first have to split our DISCO outputs because a single gene tree can yield more than one subtree if it is large enough and informative. Then, you can recreate these orthogroups.

```bash
# eleminare gli ogetti a dimensione zero 
find . -size 0 -delete 

ln -s /home/PERSONALE/mirko.martini3/Lab_CompGeno/00_practice/99_scripts/split_disco_output.sh .
#!/bin/bash

# Script to split the DISCO outputs into individual trees and recreate orthogroups based on the original sequences.
# $1 is the path to the original orthogroup sequences folder from OrthoFinder.

echo "Splitting DISCO outputs ..."

mkdir split

# Split the multiline output in multiple outputs
for disco in *.nwk; do
        OGname=$(basename -s .nwk "$disco")
        split -d -a 2 -l 1 --additional-suffix=.nwk "$disco" split/"$OGname"_
done

mkdir ../disco_OG

# Define original sequence folder with $1
OG_folder=$(realpath $1)

# recreate orthogroups using original ones. It is MANDATORY to substitute all '-' with '_' because it is te only way to grap exactly
# the meant sequence.

echo "Recreating orthogroups ..."

cd split

for tree in *_*.nwk; do
    name="${tree%.nwk}"
    OG="${name%%_*}"  # Extract the part before the number
    output="../../disco_OG/$name.faa"

    # Extract unique sequence names from tree
    grep -o -E "[A-Z][a-z]{5}\|.[^:]+" "$tree" | sort -u > tmp_seqs.txt

    # Extract sequences in one go using awk
    awk -v seqs=tmp_seqs.txt '
        function normalise(id) {
            gsub(/-/, "_", id)
            return id
        }

        BEGIN {while ((getline id < seqs) > 0)
            wanted[normalise(id)] = 1
            close(seqs)
        }

        /^>/ {id = substr($0, 2)
            keep = (normalise(id) in wanted)
        }

        keep { print }
    ' "$OG_folder/$OG.fa" >> "$output"
done

# Clean up temporary file
rm -f tmp_seqs.txt

# per lanciare il script
bash ../split_disco_output.sh ../00_orthofinder/Results_Dec14/Orthogroup_Sequences/
```
ricrea gli ortogruppi, 
per chiascun albero .nwk
per ciascun albero nome del albero il nome del ortogruppo, senza quello che c'è dopo l'underscore
in nwk in .faa estarre tutti i header
estratto tutto quello crea un file temperaneo 
awk va a cercare la sequenza aminoacidica
tutti i trattini in underscore 
awk legge il file seq (file di sequenze temperanea) 
wanted che prevede l'applicazione normalise
begin ha lavorato sulla variabile seqs 
id ciascuna riga viene tolto
prima del secondo carattere 
keep noramlise id in wanted 
id del ogetto partendo da seqs 
tutto questo sarà scritto nel output 


```bash
mv disco_OG 02_disco_OG/
```

## Alignments and trimming
Alineamento identificare le posizioni ortologhe 
mafft e bmge usiamo 
abbiamo bisogno di fare la nostra filogenesi 
quali e quante sequenze uttilizziamo? 
200 ortogruppi (i sigol copy e completed) una copia solo in tutte le specie 
cosi che informazione per tutte le specie
```
cd ../00_orthofinder/Results_Dec14/Single_Copy_Orthologue_Sequences/
ls | wc -l
4906 (è tantissmo perchè le nostre specie sono molto vicine) 
estraiamo 200 sequence a caso per fare l'analisi
ls *.fa | shuf -n200
cd ../
mkdir 05_tree/
cd 05_tree/
 mkdir 00_species
cd 00_species/
 mkdir 00_orthogroups
cd 00_orthogroups/
# cancellare la stringa davanti vogliamo solo il numero del ortogruppo:
ls ../../../00_orthofinder/Results_Dec14/Single_Copy_Orthologue_Sequences/*.fa | shuf -n200 > OG_for_speciestree.txt
sed 's|../../../00_orthofinder/Results_Dec14/Single_Copy_Orthologue_Sequences/||; s/.fa//' OG_for_speciestree.txt | head
# -i in place sostituisce
sed -i 's|../../../00_orthofinder/Results_Dec14/Single_Copy_Orthologue_Sequences/||; s/.fa//' OG_for_speciestree.txt | head
head OG_for_speciestree.txt
 mkdir 00_alignments
 conda activate sequence
for OG in $(cat OG_for_speciestree.txt); do mafft --auto --anysymbol ../../../02_disco_OG/"$OG"_00.faa > 00_alignments/"$OG"_00_aligned.faa; done

```




