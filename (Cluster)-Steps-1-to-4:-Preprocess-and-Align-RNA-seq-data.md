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

**Step 3: Analyzing Sequence quality with FastQC**

Install fastqc 
```
conda install -c bioconda fastqc --yes
```


**Old alternative:** _Not necessary to do this, but good for learning purposes_ 

Run FastQC by 1) creating a job file in the "batch_files" folder.
```
nano job1_fastqc.sh
```
2) copy and paste following into your new file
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

