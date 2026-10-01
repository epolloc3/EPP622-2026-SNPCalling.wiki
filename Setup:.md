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

Copy raw data into 02_test directory:

```
cd ../../test2

cp -r reads /lustre/isaac24/proj/UTK0505/<your_username>/02_test/raw_reads
```



