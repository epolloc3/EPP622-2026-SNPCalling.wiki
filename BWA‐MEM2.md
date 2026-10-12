Time to Map reads to a reference genome! 

Start in your analyses directory:
```
/lustre/isaac24/proj/UTK0505/yourusername/test2/analyses
```
make a directory for bwamem2
```
mkdir bwamem2
cd bwamem2
```
link reference files: 

```
ln -s /lustre/isaac24/proj/UTK0505/test2/ref/sacCer3.fa .
bwa-mem2 index sacCer3.fa
```
link trimmed files
```
ln -s ../fastp_trimmed/*trimmed.fastq.gz .
```
now lets make a loop to go over every trimmed file 
```
for R1 in ../fastp_trimmed/*_R1.trimmed.fastq.gz
do
    R2="${R1/_R1/_R2}"

    
    SAMPLE="${R1##*/}"
    
    SAMPLE="${SAMPLE%_R1.trimmed.fastq.gz}"

    echo "$R1"
    echo "$R2"
    echo "$SAMPLE"

    bwa-mem2 mem \
        sacCer3.fa \
        -t 2 \
        $R1 \
        $R2 \
      | samtools sort \
        -@ 2 \
        -o $SAMPLE.sorted.bam \
        -

    samtools index "$SAMPLE.sorted.bam"

done
```


Time to run stats on our mapping. Lets write a for loop to aggregate: 

```
for bamfile in *bam
do
	SAMPLE=${bamfile%.sorted.bam}
	echo $SAMPLE

	samtools stats -@ 2 $bamfile > $SAMPLE.stats.txt
	samtools flagstat -@ 2 $bamfile > $SAMPLE.flagstat.txt
	samtools coverage $bamfile > $SAMPLE.coverage.txt

done
```

Look at output files: 

```
multiqc . 
```
open a new tab and scp onto computer

```
scp yourusername@sphinx.ag.utk.edu:/lustre/isaac24/proj/UTK0505/yourusername/test2/analyses/bwamem2/multiqc_report.html .
```

Results:
