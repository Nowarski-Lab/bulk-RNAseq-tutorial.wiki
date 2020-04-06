Adapted from https://github.com/twbattaglia/RNAseq-workflow

**Step 1: Import RNA-seq data into input folder**

Whatever .fastq.gz files you have, put them in your input folder. The following is example/sample data:
```
wget -P input/ ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR137/001/SRR1374921/SRR1374921.fastq.gz
wget -P input/ ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR137/002/SRR1374922/SRR1374922.fastq.gz
wget -P input/ ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR137/003/SRR1374923/SRR1374923.fastq.gz
wget -P input/ ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR137/004/SRR1374924/SRR1374924.fastq.gz
```
**Step 2: Make and upload CSV file with sample names into input folder**

Make a .csv file with column A containing your sample names. Each row contains 1 sample name. Upload it to the input folder. If using MobaXterm, use the "upload" button on the top of your file explorer. You should get a Duo notification to approve the file transfer.

**Step 3a: Analyzing Sequence quality with FastQC**

**Old alternative:** _Not necessary to do this, but good for learning purposes_ 

Run FastQC by creating a job file in the "batch_files" folder using `nano job1_fastqc.sh`.
Copy and paste following into your new file
```
#!/bin/bash
#SBATCH -c 1                               # Request one core
#SBATCH -N 1                               # Request one node (if you request more than one core with -c, also using
                                           # -N 1 means all cores will be on the same node)
#SBATCH -t 0-01:00                         # Runtime in D-HH:MM format
#SBATCH -p short                           # Partition to run in
#SBATCH --mem=5G                          # Memory total in MB (for all cores)
#SBATCH -o hostname_%j.out                 # File to which STDOUT will be written, including job ID
#SBATCH -e hostname_%j.err                 # File to which STDERR will be written, including job ID
#SBATCH --mail-type=FAIL                    # Type of email notification- BEGIN,END,FAIL,ALL
#SBATCH --mail-user=misraadi@mit.edu   # Email to which notifications will be sent


# Run FastQC
module purge

module load fastqc

for i in ../input/*.fastq.gz
do
        fastqc -o ../results/1_initial_qc/ $i
done
```

***Better alternative:*** Use a snakemake file to create a workflow, and first step is fastqc step:

First edit your config file using `nano ~/.config/snakemake/slurm/config.yaml`. Number of jobs should equal to number of samples you have. Copy and paste the following:

```
jobs: 4
cluster: "sbatch -p {params.partition} -t {resources.time_min} --mem={resources.mem_mb} -c {resources.cpus} -o hostname_%j.ou$
default-resources: [cpus_long=0, mem_mb_long=0,time_min=60, cpus=1, mem_mb=2000]
resources: [cpus_long=30, mem_mb_long=5000]
```

Then create a snakefile in your "batch_jobs" folder. Use `nano job1_fastqc.snakefile`. Then, copy and paste the following into it:
```
import pandas as pd
samples = pd.read_csv('../input/mouse_sample_list.csv') # A list of 4 samples
samples = [samples.iloc[x,0] for x in range(samples.shape[0])]
print(samples)

rule all:
    input: expand("../results/1_initial_qc/{sample}_fastqc.{ext}", sample = samples, ext =['zip','html'])

rule FastQC:
    input: "../input/{samples}.fastq.gz"
    output: "../results/1_initial_qc/{samples}_fastqc.zip", "../results/1_initial_qc/{samples}_fastqc.html"
    params: partition = 'short'
    shell:
     """
     module purge
     module load fastqc
     fastqc -o ../results/1_initial_qc/ {input}
     """
```
Execute using `snakemake -s job1_fastqc.snakefile --profile slurm --jobs 4`

**Step 3b: Analyzing Sequence quality with Trim-Galore**

Run Trim-Galore by creating a job file in the "batch_files" folder using `nano job1_trimGalore.snakefile`.
Copy and paste following into your new file:

```
import pandas as pd
samples = pd.read_csv('../input/mouse_sample_list.csv') # A list of 4 samples
samples = [samples.iloc[x,0] for x in range(samples.shape[0])]
print(samples)

rule all:
    input: expand("../results/2_trimmed_output/{sample}_trimmed.fq.gz",sample=samples)

rule FastQC:
    input: "../input/{samples}.fastq.gz"
    output: "../results/2_trimmed_output/{samples}_trimmed.fq.gz",
        "../results/2_trimmed_output/{samples}_trimmed_fastqc.html",
        "../results/2_trimmed_output/{samples}_trimmed_fastqc.zip",
        "../results/2_trimmed_output/{samples}.fastq.gz_trimming_report.txt"
    params: partition = 'short'
    shell:
     """
     trim_galore --quality 20 --fastqc --length 25 -o ../results/2_trimmed_output/ {input}
     """
```

**Step 4: Remove rRNA computationally**

Run SortMeRna. First we need to set it up, assuming you already installed the bioconda project from Step 0. Start off at the `~/RNAseq_tutorial_1/` directory. Then:

```
# Download the sortmerna package (~2min) into sortmerna_db folder
wget -P sortmerna_db https://github.com/biocore/sortmerna/archive/2.1b.zip

# Decompress folder 
unzip sortmerna_db/2.1b.zip -d sortmerna_db

# Move the database into the correct folder
mv sortmerna_db/sortmerna-2.1b/rRNA_databases/ sortmerna_db/

# Remove unnecessary folders
rm sortmerna_db/2.1b.zip

# Save the location of all the databases into one folder
sortmernaREF=sortmerna_db/rRNA_databases/silva-arc-16s-id95.fasta,sortmerna_db/index/silva-arc-16s-id95:\
sortmerna_db/rRNA_databases/silva-arc-23s-id98.fasta,sortmerna_db/index/silva-arc-23s-id98:\
sortmerna_db/rRNA_databases/silva-bac-16s-id90.fasta,sortmerna_db/index/silva-bac-16s-id95:\
sortmerna_db/rRNA_databases/silva-bac-23s-id98.fasta,sortmerna_db/index/silva-bac-23s-id98:\
sortmerna_db/rRNA_databases/silva-euk-18s-id95.fasta,sortmerna_db/index/silva-euk-18s-id95:\
sortmerna_db/rRNA_databases/silva-euk-28s-id98.fasta,sortmerna_db/index/silva-euk-28s-id98
```

Change into the `sortmerna_db/sortmerna-2.1b/` directory. Run: `bash ./build.sh`. Then navigate back to `~/RNAseq_tutorial_1/`. Run `sortmerna_db/sortmerna-2.1b/indexdb_rna --ref $sortmernaaREF`

