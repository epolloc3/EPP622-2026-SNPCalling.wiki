Next, we will look at fastp.

Start in this directory in your snps environment 

```
/lustre/isaac24/proj/UTK0505/<your_username>/test2/analyses
```
Make a directory for your trimmed samples
```
mkdir 



write a for loop to apply fastp 

```
for R1 in Sample_*_R1.fastq.gz
do
    basename=$(echo "$R1" | sed 's/_R1.fastq.gz//')

    echo "$R1"
    echo "$basename"


    fastp --in1 ${basename}_R1.fastq.gz \
        --out1 fastp_trimmed/${basename}_R1.trimmed.fastq.gz \
        --in2 ${basename}_R2.fastq.gz \
        --out2 fastp_trimmed/${basename}_R2.trimmed.fastq.gz \
        --trim_poly_g \
        --detect_adapter_for_pe \
        --thread 2 \
        --json fastp_trimmed/${basename}.fastp.json \
        --html fastp_trimmed/${basename}.fastp.html
done
```
scp fastp.html in a new tab
```
scp yourusername@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/yourusername1/analyses/fastp/\*html .
```



