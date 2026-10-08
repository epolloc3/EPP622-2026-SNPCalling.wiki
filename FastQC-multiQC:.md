Fastqc/multiqc application evaluates the quality of raw reads. 

**Make sure your snps environment is activated before beginning and fastqc multiqc is installed in conda**

```
conda activate snps
conda install fastqc
conda install multiqc
```


Start in this directory: 
```
/lustre/isaac24/proj/UTK0505/<your_username>/test2
```

Make a directory for analyses: 
```
mkdir analyses
cd analyses
```
get symbolic links 

```
ln -s ../raw_reads/*fastq.gz .
ls -l
```
Apply for loop to fastqc: 
```
for file in *fastq.gz
do 
    fastqc -t 2 $file
done
```
Apply multiqc:

```
multiqc . 
```
output should be multiqc_report.html. Next, lets scp onto our laptop

```
scp yourusername@sphinx.ag.utk.edu:/lustre/isaac24/proj/UTK0505/<your_username>/test2/analyses/multiqc_report.html .
```
