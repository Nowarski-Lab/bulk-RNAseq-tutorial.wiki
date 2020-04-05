Adapted from https://github.com/twbattaglia/RNAseq-workflow

**Step 1: Import RNA-seq data into input folder**

Whatever .fastq.gz files you have, put them in your input folder. The following is example/sample data:
```
wget -P input/ ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR137/001/SRR1374921/SRR1374921.fastq.gz
wget -P input/ ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR137/002/SRR1374922/SRR1374922.fastq.gz
wget -P input/ ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR137/003/SRR1374923/SRR1374923.fastq.gz
wget -P input/ ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR137/004/SRR1374924/SRR1374924.fastq.gz
```

**Step 2: Analysing Sequence quality with FastQC**

Install fastqc and run it on input files
```
conda install -c bioconda fastqc --yes

# Run FastQC
fastqc \
-o results/1_initial_qc/ \
--noextract \
input/sample.fastq
```
# so for the example samples, it'll look like:
```
fastqc -o results/1_initial_qc/ --noextract input/SRR1374921.fastq
fastqc -o results/1_initial_qc/ --noextract input/SRR1374922.fastq
fastqc -o results/1_initial_qc/ --noextract input/SRR1374923.fastq
fastqc -o results/1_initial_qc/ --noextract input/SRR1374924.fastq
```
