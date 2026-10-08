Next, we will look at fastp.

Start in this directory in your snps environment 

```
/lustre/isaac24/proj/UTK0505/<your_username>/test2/analyses
```

Make a directory for the trimmed files

``` 
mkdir 00fastp
cd 00fastp
```

symbolically link fastq.gz files into 00fastp
```
ln -s ../../raw_reads/*gz
```

make another directory in 00fastp for our trimmed files

```
mkdir fastp_trimmed
```

write a for loop to apply fastp 

```
for R1 in ../*_R1.fastq.gz; 
do     
   basename=$(echo "$R1" | xargs basename | sed 's/_R1.fastq.gz//')
   echo $R1
   echo $basename


   fastp   --in1 ${basename}_R1.fastq.gz         
       --out1 ${basename}_R1.trimmed.fastq.gz         
       --in2 ${basename}_R2.fastq.gz
       --out2 ${basename}_R2.trimmed.fastq.gz         
       --detect_adapter_for_pe         
       --thread 2         
       --json ${basename}.fastp.json          
       --html ${basename}.fastp.html
done
```

run multiqc again on trimmed files 

```
scp multiqc_data


