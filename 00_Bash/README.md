# 00_Bash: Command Line Notes
This document contains basic Bash commands and notes for the *Laboratorio di Genomica Comparata* course.

---

## 1. Basic Navigation & File Operations

| Command | Description | Example |
| :--- | :--- | :--- |
| `pwd` | Show your current folder (working directory) | `pwd` |
| `ls` | List files and folders in the current directory | `ls` |
| `cd <dir>` | Change directory (`cd` alone goes to `~` home; `cd ..` goes one folder up) | `cd ~/Lab_Gen_Comparata` |
| `mkdir <dir>` | Create directory (`-p` creates nested subdirectories at once) | `mkdir -p project/{data,scripts}` |
| `cp <src> <dst>` | Copy a file or directory (`-r` for directories; `.` means current folder) | `cp file.txt .` |
| `mv <src> <dst>` | Move or rename a file or directory | `mv old.txt new.txt` |
| `ln -s <target> .` | Create a symbolic link (shortcut) in the current directory (`.`) | `ln -s /abs/path/to/file.fasta .` |
| `rm <file>` | Delete a file permanently (**use with caution!**) | `rm temp.txt` |
| `rm -r <dir>` | Delete a folder and everything inside it | `rm -r old_folder/` |

Moving through multiple folders at once (using `../../` or chaining subfolders with `Tab` auto-completion):
```bash
cd ../../                         # Move up two directory levels
cd Lab_Gen_Comparata/03.../00.../ # Chain folders and complete names with Tab
```

*Tipp: Avoid spaces in file and directory names—use underscores (`_`) or hyphens (`-`) instead.*


## 2. Reading, Inspecting & Editing Files

| Command | Description | Example |
| :--- | :--- | :--- |
| `cat <file>` | Print the full content of a file to standard output (good for small files) | `cat stats.log` |
| `less <file>` | Open a file for interactive scrolling (`q` to quit; `less -S` keeps long lines on a single line) | `less -S sequences.fastq` |
| `head -n 10 <file>` | Show the first 10 lines of a file (or inspect the start of a piped stream) | `head -n 10 genome.fasta` |
| `tail -n 10 <file>` | Show the last 10 lines of a file (or use `tail -f` to follow a growing log file) | `tail -n 10 genome.fasta` |
| `wc -l <file>` | Count total lines in a file (`wc` alone shows lines, words, and characters) | `wc -l reads.fastq` |
| `nano <file>` | Create or open a text/script file in the terminal to edit and save | `nano mapping.sh` |

## 3. Redirection & Pipes (`|`)

- `>` : Redirect standard output to a file (overwrites existing content).
- `>>` : Append standard output to the end of an existing file without deleting its contents.
- `2>` : Redirect standard error (warnings/messages) to a file.
- `|` (Pipe) : Pass the standard output of one command directly as the standard input of the next command—without needing an intermediate file. Only the first command in a pipe takes the original input file.

**Examples:**
```bash
grep ">" input.fasta | wc -l > sequence_count.txt   # Count FASTA sequences and save total
grep "word" file1 | sed 's/ /\t/g' | head -n 10     # Chain commands and peek at first 10 lines
```

## 4. Text Processing Tools (`grep`, `awk`, `sed`)

**`grep` (Search for text patterns in files or streams):**
```bash
grep ">" genome.fasta          # Print all lines matching ">" (e.g. FASTA headers)
grep -c ">" genome.fasta       # Count how many lines match ">"
grep -v "^#" annotation.gff3   # Invert match: exclude lines starting with "#"
grep -i "pattern" file.txt     # Case-insensitive search
```

**`awk` (Column extraction and processing):**
```bash
awk '{print $1}' table.tsv     # Print only the first column of a table
```

**`sed` (Search and replace text):**
```bash
sed 's/old/new/g' file.txt     # Replace every occurrence of "old" with "new"
```
### Tricks from Protein Formatting
- **`sed -E` with `(...)` and `\1`:** Matches a part of a line in `(...)` and reuses it as `\1` in the replacement (for example, grabbing the protein name after `name=`).
- **`<(command)` (Process substitution):** Feeds the output of a command (like `grep ">" file.faa`) into another tool as if it were a file—without saving a temporary file.
- **`awk` counter (`++count`):** Loops through lines and numbers headers one by one (`>Anoste|protein1`, `>Anoste|protein2`, ...), while leaving sequence lines as they are.
- **`basename -s .faa`:** Cuts off the `.faa` ending from a filename (for example, `species.faa` becomes `species`).
- **`sed -i`:** Overwrites the file directly instead of only printing to the screen (test without `-i` first!).


## 5. File Permissions & Running Scripts

Start Bash scripts (`.sh`) with a shebang (`#!/bin/bash`) and add comments (`#`) explaining what each step does:
```bash
#!/bin/bash
# Description: Example script for mapping reads
```

Make a script executable and run it:
```bash
chmod +x script.sh    # Make script executable
./script.sh           # Execute script
```

## 6. Essential Keyboard Shortcuts

- **`Tab` (Auto-completion):** Type the first few letters of a command, file, or folder name and press `Tab`. Press `Tab` twice to see all matching options.
- **`Up / Down Arrows` (Command history):** Scroll back and forward through previously used commands.
- **`Home` / `Ctrl + a`:** Move cursor to the beginning of the current line.
- **`End` / `Ctrl + e`:** Move cursor to the end of the current line.
- **`Ctrl + c` (Cancel):** Stops and cancels a running command immediately.
- **`Ctrl + l` or `clear` (Clear screen):** Clears the terminal window to keep your workspace clean.


## 7. Check That Files Are Not Empty (`ll`)
After downloading or generating files, always verify that none of them are empty (`0` bytes) by checking the **5th column** (file size) in `ll` (`ls -l`):
```bash
ll          # List files with detailed info; check column 5 (size in bytes) to ensure it is > 0
ls -lh      # Same output with human-readable file sizes (K, M, G)
```

## 8. Automating Tasks with `for` Loops or `while`
A `for` loop iterates sequentially over all matching files in a directory and runs the same command on each file:
```bash
for var in *; do command "$var" -o ${var/.ext/_new.ext}; done
```
- for var in * : Loops through every file in the current folder and assigns its name to the variable $var.
- do ... done : Marks the beginning and end of the loop body (both keywords are required).
- ${var/.gff/_longest.gff} : Parameter substitution—replaces .gff in the original filename with _longest.gff for the output file (do not wrap ${...} in double quotes).

A `while` loop runs as long as a condition remains true—for example, reading a tab-separated file line by line (as used in 00_data/download_dataset.sh):
```bash
while IFS=$'\t' read -r col1 col2 col3; do command "$col1" "$col3"; done < table.tsv
```
- while IFS=$'\t' read -r col1 col2 col3 : Reads each tab-separated row from the input file and stores the columns in variables ($col1, $col2, $col3).
- done < table.tsv : Feeds the file table.tsv line by line into the loop until the end of the file is reached.

