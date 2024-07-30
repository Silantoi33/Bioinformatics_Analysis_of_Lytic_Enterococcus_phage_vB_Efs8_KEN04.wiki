Welcome to the Bioinformatics_Analysis_of_Lytic_Enterococcus_phage_vB_Efs8_KEN04 wiki!
#### Downloading Phage Sequences
`fastq-dump --split-files SRR28445057`

#### Quality Check (QC)
1. Create output directory- `mkdir QC_reports`
2. Install fastqc using conda
3. Run QC- `fastqc SRR28445057_1.fastq SRR28445057_2.fastq --outdir QC_reports`

#### Trimming using fastp
1. Install fastp using conda `conda install -c bioconda fastp`
2. Trimming- `fastp -i SRR28445057_1.fastq -I SRR28445057_2.fastq -o trimmed_SRR28445057_1.fastq -O trimmed_SRR28445057_2.fastq \
      -q 20 -u 30 -h fastp_report.html -j fastp_report.json`
"This command performs quality trimming with a threshold of 20, allows up to 30% of unqualified bases per read, and generates both an HTML and a JSON report."

#### Assembling using shovill
1. Install shovill using conda- `conda install -c bioconda shovill`
2. Assembling- `shovill --R1 trimmed_SRR28445057_1.fastq --R2 trimmed_SRR28445057_2.fastq --outdir shovill_output --depth 50 --cpus 4 --ram 7.62`

#### Downloading reference genome.
1. Sudo apt install entrez- `sudo apt install ncbi-entrez-direct` `sudo apt install acedb-other`
2. Download the Complete genome of Φ KEN04 accession number PP582180- 
```
efetch -db nucleotide -id PP582180 -format fasta > PP582180.fasta
```
This command will fetch data from NCBI databases

`efetch`: This command fetches data from NCBI databases.
`-db` nucleotide: Specifies the nucleotide database.
`-id PP582180`: Specifies the accession number of the genome you want to download.
`-format fasta`: Specifies the format of the output file (FASTA).
`> PP582180.fasta`: Redirects the output to a file named PP582180.fasta