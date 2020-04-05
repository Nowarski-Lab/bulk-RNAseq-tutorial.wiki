Adapted from: https://github.com/twbattaglia/RNAseq-workflow

Set up Miniconda (python):
```
# Download the Miniconda3 installer to your home directory (Only for LINUX or Cluster)
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda.sh
# Run the miniconda installation
bash miniconda.sh -b -f -p ~/miniconda
# Add miniconda to the system path
echo 'PATH="$HOME/miniconda/bin:$PATH' >> ~/.bash_profile
# Source system file to activate miniconda
source ~/.bash_profile
```
Install git and configure RNASeq directory
```
# Install git (if needed)
conda install -c anaconda git wget --yes
# Clone this repository with folder structure into the current working folder
git clone https://github.com/twbattaglia/RNAseq-workflow RNASeq_tutorial_1
# Change directory into the new folder
cd RNASeq_tutorial_1
```
