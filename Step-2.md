## Step 2: Read Trimming and Filtering (fastp)

WARNING: Because these reads are simulated, fastp fails to identify that they need poly-G tail trimming. Turn that on with a flag.

ADVICE: Its easier to compare the reads pre and post trimming if you run multiqc on the results of fastqc of the trimmed files (and do not use the .json files from fastp).

### Commands

Comments 

```bash
# activate snps conda environment if not already done
conda activate snps
cd /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses
mkdir fastp
cd fastp
# link raw data
ln -s /lustre/isaac24/proj/UTK0505/rkucera/test2/reads/*gz .
# create loop for fastp
nano fastp_loop
#below is code for loop, with poly G trim included:
for R1 in /lustre/isaac24/proj/UTK0505/rkucera/test2/reads/*_R1.fastq.gz
do
    basename=$(echo "$R1" | sed 's/_R1.fastq.gz//')
    echo $R1
    echo $basename


    fastp   --in1 ${basename}_R1.fastq.gz \
        --out1 ${basename}_R1.trimmed.fastq.gz \
        --in2 ${basename}_R2.fastq.gz \
        --out2 ${basename}_R2.trimmed.fastq.gz \
        --detect_adapter_for_pe \
        --trim_poly_g \
        --thread 32 \
        --json ${basename}.fastp.json \
        --html ${basename}.fastp.html

done
```
## Move results to fastp, to keep things organized!
```bash
mv /lustre/isaac24/proj/UTK0505/rkucera/test2/reads/*trimmed.fastq.gz \
   /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastp/

mv /lustre/isaac24/proj/UTK0505/rkucera/test2/reads/*.fastp.json \
   /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastp/

mv /lustre/isaac24/proj/UTK0505/rkucera/test2/reads/*.fastp.html \
   /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastp/
```

MultiQC gives a rounded number for total reads and does not report total bases per sample. To find out those numbers use this:

```
for f in *.fastq.gz; do
  echo -ne "$f\t"
  zcat "$f" | awk 'NR%4==2{r++; b+=length($0)} END{printf "%d\t%d\t%.1f\n", r, b, b/r}'
done | column -t
```

This gives the total reads, then the total bases, then the average read length for each file.

### Results

multiqc report path and name: `   /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastp/fastp_multiqc_report.html/`

For each sample, report R1 + R2. Use the reference genome size above to calculate coverage.

| Sample | Reads before | Reads after | Mean length before | Mean length after |
| --- | --- | --- | --- | --- |
| A | 804650+804650 | 804650+804650 | 150+150 | 150+150 |
| B | 160930+160930 | 160930+160930 | 150+150 | 150+150 |
| C | 804650+804650 | 788629+788629 | 150+150 | 125.9+125.8 |
| D | 804650+804650 | 804650+804650 | 150+150 | 150+150 |