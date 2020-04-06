Adapted from: https://github.com/twbattaglia/RNAseq-workflow

Set up Miniconda (python):
```
# Download the Miniconda3 installer to your home directory (Only for LINUX or Cluster)
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda.sh
# Run the miniconda installation
bash miniconda.sh -b -f -p ~/miniconda
# Add miniconda to the system path
echo 'PATH=$HOME/miniconda/bin:$PATH' >> ~/.bash_profile
# Source system file to activate miniconda
source ~/.bash_profile
# Add bioinformatic channels for downloading required packages
conda config --add channels conda-forge
conda config --add channels defaults
conda config --add channels r
conda config --add channels bioconda

# Install packages
conda install -c bioconda fastqc --yes #Install fastqc for QC
conda install -c bioconda trim-galore --yes #Install trim-galore for trimming+QC
conda install -c bioconda star --yes # Install biostar for genome alignment
conda install -c bioconda subread --yes #Install subread to do featureCounts
conda install -c bioconda multiqc --yes #Install multiQC to visualize all QC data

# Install sortmerna to remove rRNA computationally
# download the installer into your home directory of your choice (substitute the release version as desired)
mkdir sortmerna
cd sortmerna
wget https://github.com/biocore/sortmerna/releases/download/v4.0.0/sortmerna-4.0.0-Linux.sh

# run the installation
bash sortmerna-4.0.0-Linux.sh --skip-license
export PATH=$HOME/sortmerna/bin:$PATH
# test the installation
sortmerna --version


# Install snakemake to perform parallelized operations.
conda install -c bioconda snakemake
# Make a slurm profile in your config directory called `config.yaml`
mkdir -p ~/.config/snakemake/slurm
# This opens the nano text editor to edit your `config.yaml` file
nano ~/.config/snakemake/slurm/config.yaml 
```
Copy and paste the following into your `config.yaml` file
```
jobs: 10
cluster: sbatch
use-conda: true
# Save and exit out of editor
```

Install git and configure RNASeq directory
```
# Install git (if needed)
conda install -c anaconda git wget --yes
# Clone this repository with folder structure into the current working folder
git clone https://github.com/twbattaglia/RNAseq-workflow RNASeq_tutorial_1
# Change directory into the new folder
cd RNASeq_tutorial_1
# Make a directory to store your job batch files
mkdir batch_files
```
Download Mouse genome into your genome folder
```
# Download genome fasta file into the genome/ folder
wget -P genome/ ftp://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M24/GRCm38.p6.genome.fa.gz
# Download annotation file into the annotation/ folder
wget -P annotation/ ftp://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M24/gencode.vM24.annotation.gtf.gz

# Decompress files for use with tools
gunzip genome/GRCm38.p6.genome.fa.gz
gunzip annotation/gencode.vM24.annotation.gtf.gz