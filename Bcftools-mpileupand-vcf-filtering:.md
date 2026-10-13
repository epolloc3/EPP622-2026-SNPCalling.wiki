Next we are going to find variants and begin snp calling after this our output should be a VCF files:

first install bcf tools:
```
conda install bioconda::bcftools 
```

make a bcftools directory from your analyses directory
```
mkdir bcftools
cd bcftools
```

link to bam files and index files (one file)
```
ln -s ../bwamem2/Sample_A.sorted.bam .
ln -s ../bwamem2/Sample_A.sorted.bam.bai .
```
 
mpileup goes through the positions in the reference genome and collects bases from the alignments and computes the likelihood of the possible genotypes.
```
bcftools mpileup \
  -f /lustre/isaac24/proj/UTK0505/test2/ref/sacCer3.fa \
  -a AD,ADF,ADR,DP,SP \
  -q 5 \
  -d 250 \
  -Ou \
  -o Sample_A.pileup.bcf \
  Sample_A.sorted.bam
```

What is mpileup doing?
```
bcftools index Sample_A.pileup.bcf
bcftools view -r Chr01:10000-200000 Sample_A.pileup.bcf | tail
```
Next, turn the likelihoods into actual genotypes.
```
bcftools call \
  -m \
  -v \
  -Ob \
  -o Sample_A.raw.bcf \
  Sample_A.pileup.bcf
```
Take a look at the genotypes:

```
bcftools index Sample_A.raw.bcf
bcftools view -r Chr01:10000-2000000 Sample_A.raw.bcf | tail
```
look at how many variants we have in the results:
```
bcftools stats  Sample_A.raw.bcf > raw.stats.txt
```
Next, Lets filter:
```
bcftools filter -i 'TYPE="snp" & INFO/MQ>=40 & FORMAT/DP>=10' -o Sample_A.filteredMQ40DP10.bcf Sample_A.raw.bcf
bcftools stats Sample_A.filteredMQ40DP10.bcf > Sample_A.filteredMQ40DP10.stats.txt
```
```
bcftools view --types snps -m2 -M2 -Oz -o Sample_A.filteredMQ40DP10Biallelic.vcf.gz Sample_A.filteredMQ40DP10.bcf
bcftools stats Sample_A.filteredMQ40DP10Biallelic.vcf.gz > Sample_A.filteredMQ40DP10Biallelic.stats.txt
```
Repeat with the next 3 samples...

Make a file of bams
```
ls ../bwamem2/*bam > bam_list.txt
```
Now, lets run our SNP calling:
```
bcftools mpileup \
  -Ou \
  -q 5 \
  -b bam_list.txt \
  -f /lustre/isaac24/proj/UTK0505/test2/ref/sacCer3.fa \
  -a AD,ADF,ADR,DP,SP | \
bcftools call \
  -m \
  -v \
  -Oz \
  -o Sample_A.raw.vcf.gz 

bcftools stats  Sample_A.raw.vcf.gz > Sample_Araw.stats.txt
bcftools filter -i 'TYPE="snp" & INFO/MQ>=40 & FORMAT/DP>=10' -o Sample_A.filteredMQ40DP10.vcf.gz Sample_A.raw.vcf.gz
bcftools stats Sample_A.filteredMQ40DP10.vcf.gz > Sample_A.filteredMQ40DP10.stats.txt


done