Name: Ella Pollock

Server: 

Repository URL:


> Setup to begin SNP calling:

ssh into sphinx:

```
ssh <username>@sphinx.ag.utk.edu
```

cd into folder:
 
```
cd /lustre/isaac24/proj/UTK0505/<username>
```

Make directory for test and raw reads:

```
mkdir 02_test

cd 02_test

mkdir raw_reads
```

Copy raw data into 02_test/raw_reads directory:
```
cd raw_reads/

for file in /lustre/isaac24/proj/UTK0505/test2/reads/*fastq.gz
do 
echo $file
cp $file . 
done
```

Make your data read only: 
```
chmod u-w *gz
cd ..
chmod u-w raw_reads
```
Symbolically Link files in directory: 

```
cd raw_reads
cp copy_data.sh link_data.sh
```
Modify link_data.sh
```
for file in /lustre/isaac24/proj/UTK0505/module2_data/lab_data/*fastq.gz
do
	echo $file
	ln -s $file .
done
```
```
bash link_data.sh
ls -la
```
> Setting up Miniconda 

Set up SCRATCHDIR variable:

```
nano ~/.bashrc

export SCRATCHDIR="/lustre/isaac24/scratch/<your_netid>"
```

Run this line in command line
```
source ~/.bashrc
echo $SCRATCHDIR
```
install miniconda:

```
mkdir -p $SCRATCHDIR/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O $SCRATCHDIR/miniconda3/miniconda.sh
bash $SCRATCHDIR/miniconda3/miniconda.sh -b -u -p $SCRATCHDIR/miniconda3
rm $SCRATCHDIR/miniconda3/miniconda.sh
source $SCRATCHDIR/miniconda3/bin/activate
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
$SCRATCHDIR/miniconda3/bin/conda init
source ~/.bashrc
```

>creating a conda enviroment for SNP calling 

```
conda create --name snps 
```
```
conda env list
```
```
conda activate snps
```
```
conda deactivate
conda activate snps
```
```
conda install bioconda::fastqc bioconda::multiqc bioconda::bwa-mem2 bioconda::fastp bioconda::samtools 
```
```
conda list
```


