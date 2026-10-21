Welcome to the EPP622-2026-Test2 wiki!

## Big Heading
### little heading

1. list 1
2. list 2

```
here is some code
```

here is `directory` in text

### Template pasted below
# Lab Notebook Wiki — Template

**Instructions:** Copy each the template to your own github wiki. You are welcome to break into multiple pages if that makes it easier for you, just keep all the sections.

**Every command must be copy-pasteable and complete.** Not `ran fastp on the samples`. The actual command, with the actual arguments, in a formatted code block.

**Each command needs a comment.** What are you running and why? No need to be too long, but something like "Running FastQC to check the quality of the reads."

Your Name: Ryan Kucera

Server: sphinx

Repository URL: https://github.com/rkucera2003/EPP622-2026-Test2/wiki

## Setup

Create directory and symbolically link provided files.

```bash
# Create test2 directory
mkdir test2
cd test2
# Create subdirectories
mkdir check
mkdir ref
mkdir reads
# symbolically link all content to respective directories
cd reads
ln -s ../../../test2/reads/*fastq.gz .
cd ../check
ln -s ../../../test2/check/* .
cd ../ref
ln -s ../../../test2/ref/* .
```

## Step 1: Quality Control (FastQC + MultiQC)

### Commands

```bash
cd /lustre/isaac24/proj/UTK0505/rkucera/test2
# make directory for analyses
mkdir analyses
cd analyses
# make directory for fastqc results
mkdir fastqc
```
### make loop for fastqc
```bash
nano fast_qc_loop.txt
# loop is below:
for file in ../../reads/*fastq.gz
do
        fastqc -t 8 -o . "$file"
done
```
## MultiQC
```bash
multiqc .
# this runs multiqc on all our fastqc and outputs in current directory: /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastqc
```
Comments 

```
commands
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

MultiQC report path and name: `/lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastqc/multiqc_report.html`

One sample has adapter and polyG issues, one sample has low quality, one sample has low coverage, and one is problem free. Label each sample below with its quality issues.
For each sample, report R1 + R2.

| Sample | Total reads | Total bases | Quality issues? |
| --- | --- | --- | --- |
| A | 789745+790168 | 120697500+120697500 | No issues |
| B | 159759+159826 | 24139500+24139500 | low coverage |
| C | 774439+774921 | 120697500+120697500 | adapter/polyG |
| D | 793981+795700 | 120697500+120697500 | low quality |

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

## Step 3: Alignment (bwa-mem2 + samtools)

### Commands
Comments 

```
mkdir bwamem2
cd bwamem2
ln -s /lustre/isaac24/proj/UTK0505/rkucera/test2/ref/sacCer3.fa .
ln -s /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastp/*trimmed.fastq.gz .
bwa-mem2 index sacCer3.fa
# sorted bam code
# Loop over every trimmed R1 file.
for R1 in /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bwamem2/*_R1.trimmed.fastq.gz
do
    # Get R2 name by switching R1 with R2, retaining the full path
    R2="${R1/_R1/_R2}"

    # Find the short sample name - no path
    # first, extract the filename from a full file path.
    # The ## tells Bash to find the longest possible match from
    # the beginning of the string and delete it.
    # The */ matches any text ending with a forward slash.
    SAMPLE="${R1##*/}"
    # second, remove _R1.trimmed.fastq.gz from the file name
    SAMPLE="${SAMPLE%_R1.trimmed.fastq.gz}"

    echo "$R1"
    echo "$R2"
    echo "$SAMPLE"

    bwa-mem2 mem \
        sacCer3.fa \
        -t 48 \
        $R1 \
        $R2 \
      | samtools sort \
        -@ 16 \
        -o $SAMPLE.sorted.bam \
        -

    ## Build an index
    samtools index "$SAMPLE.sorted.bam"

done

```


### Results

multiqc path and name: `/lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bwamem2/multiqc_report.html`

| Sample | % mapped | % properly paired | Mean depth |
| --- | --- | --- | --- |
| A | 100 | 100 | 20x |
| B | 100 | 100 | 4x |
| C | 100 | 100 | 16.4x |
| D | 100 | 100 | 19.1x |

## Step 4: Variant Calling (bcftools mpileup + call)

### Commands

Comments 

```
cd /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses
mkdir bcftools
cd bcftools
ln -s /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bwamem2/*.bam . 
ln -s /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bwamem2/*.bam.bai .

#for loop code bcftools
# Move into your bcftools directory
cd /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bcftools
nano bcf_loop.txt
# Reference genome path
REF=/lustre/isaac24/proj/UTK0505/rkucera/test2/ref/sacCer3.fa

# Loop over all BAM files
for BAM in *.bam
do
    SAMPLE="${BAM%.sorted.bam}"
    echo "Processing $SAMPLE"

    bcftools mpileup \
        -f "$REF" \
        -a AD,ADF,ADR,DP,SP \
        -q 5 \
        -d 250 \
        -Ou \
        --threads 32 \
        -o "${SAMPLE}.pileup.bcf"
done 

# look at mpileup
nano  index_region_view_loop.txt
# Run from /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bcftools

for SAMPLE in Sample_A Sample_B Sample_C Sample_D
do
    echo "Indexing and viewing region for $SAMPLE"

    # Index the pileup file (force overwrite if index already exists)
    bcftools index -f "${SAMPLE}.pileup.bcf"

    # View region Chr01:10000–200000 and show last few lines
    bcftools view -r Chr01:10000-200000 "${SAMPLE}.pileup.bcf" | tail
done


# Now we turn the likelihoods into actual genotypes
nano bcf_call_loop2
for PILEUP in *.pileup.bcf
do
    SAMPLE="${PILEUP%.pileup.bcf}"
    echo "Calling variants for $SAMPLE"

    bcftools call \
        -m \
        -v \
        -Ob \
        --threads 36 \
        -o "${SAMPLE}.raw.bcf" \
        "$PILEUP"
done

# now look at some genotypes
nano index_region_view_loop.txt
# Run from /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bcftools

for SAMPLE in Sample_A Sample_B Sample_C Sample_D
do
    echo "Viewing region Chr01:10000-2000000 for $SAMPLE"

    bcftools view \
        -r Chr01:10000-2000000 \
        "${SAMPLE}.raw.bcf" | tail
done

# view how many variants we got
nano stats_loop.txt

#!/bin/bash
# Run from /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bcftools

for SAMPLE in Sample_A Sample_B Sample_C Sample_D
do
    echo "Generating stats for $SAMPLE"

    bcftools stats \
        "${SAMPLE}.raw.bcf" \
        > "${SAMPLE}.raw.stats.txt"
done

# now filtering

nano filter_loop.txt
#!/bin/bash
# Run from /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bcftools

for SAMPLE in Sample_A Sample_B Sample_C Sample_D
do
    echo "Filtering SNPs for $SAMPLE"

    # Filter variants by type, mapping quality, and depth
    bcftools filter \
        -i 'TYPE="snp" & INFO/MQ>=40 & FORMAT/DP>=10' \
        -o "${SAMPLE}.filteredMQ40DP10.bcf" \
        "${SAMPLE}.raw.bcf"

    echo "Generating stats for $SAMPLE"
    bcftools stats \
        "${SAMPLE}.filteredMQ40DP10.bcf" \
        > "${SAMPLE}.filteredMQ40DP10.stats.txt"
done

# now biallelic snps
nano bcf_biallelic_snps.txt

#!/bin/bash
# Run from /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bcftools

for SAMPLE in Sample_A Sample_B Sample_C Sample_D
do
    echo "Extracting biallelic SNPs for $SAMPLE"

    # Keep only biallelic SNPs and compress output
    bcftools view \
        --types snps \
        -m2 -M2 \
        -Oz \
        -o "b${SAMPLE}.filteredMQ40DP10Biallelic.vcf.gz" \
        "${SAMPLE}.filteredMQ40DP10.bcf"

    echo "Generating stats for $SAMPLE"
    bcftools stats \
        "b${SAMPLE}.filteredMQ40DP10Biallelic.vcf.gz" \
        > "b${SAMPLE}.filteredMQ40DP10Biallelic.stats.txt"
done

# now Make file of bams
ls /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bwamem2/*bam > bam_list.txt

# run SNP calling
nano run_snp_calling
#!/bin/bash
# Run from /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bcftools

# Step 1: Generate pileup and call variants
bcftools mpileup \
  -Ou \
  -q 5 \
  -b bam_list.txt \
  -f /lustre/isaac24/proj/UTK0505/rkucera/test2/ref/sacCer3.fa \
  -a AD,ADF,ADR,DP,SP | \
bcftools call \
  -m \
  -v \
  -Oz \
  -o test2_data.raw.vcf.gz

# Step 2: Generate stats for raw variants
bcftools stats test2_data.raw.vcf.gz > test2_data.raw.stats.txt

# Step 3: Filter SNPs by quality and depth
bcftools filter \
  -i 'TYPE="snp" & INFO/MQ>=40 & FORMAT/DP>=10' \
  -o test2_data.filteredMQ40DP10.vcf.gz \
  test2_data.raw.vcf.gz

# Step 4: Generate stats for filtered variants
bcftools stats test2_data.filteredMQ40DP10.vcf.gz > test2_data.filteredMQ40DP10.stats.txt










```

### Results

bcftools stats report path and name: `_______`

## Step 5: Filtering (bcftools filter)

### Commands

I am going to try a gentle filtering and more stingent filtering. (WARNING: These are different filters than what we have seen in class.)

Gentle: exclude variants with a QUAL less than 20 or less than 5 total read depth across all samples.

Stringent: exclude variants with a QUAL less than 30 or less than 10 total read depth across all samples or a site level mapping quality (root mean square) of less than 40

```bash
#filtering gentle

#filtering stringent
```

```bash
# bcftools stats on gentle
# bcftools stats on stringent
```

### Results

bcftools stats report path and name for gentle filtering: `_______`

bcftools stats report path and name: for stringent filtering: `_______`

| VCF | number of SNPs |
| --- | --- |
| raw | 4920 |
| gentle | 4860 |
| stringent | 4771 |

## Step 6: Evaluation Against the Truth Set

### Commands

Link to the provided evaluate_snps_v4.py and truth_snps.vcf. Find the precision, recall and F1 for gently filtered and stringently filtered SNP sets.

Example of how to run evaluate_snps_v4.py:

```bash
python3 evaluate_snps_v4.py \
    --truth truth_snps.vcf --calls <yourvcffile> \
    --all-samples --tag strict --outdir outdir
```

```
code
```

## Directory structure

From `this folder` that holds all my analysis, here is the directory structure (paste the output of: `tree .`):

```
#output of tree command:
```

### Results

| Sample | Filter | TP | FP | FN | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | raw | \- | \- | \- | \- | \- | \- |
| A | gentle | \- | \- | \- | \- | \- | \- |
| A | strict | \- | \- | \- | \- | \- | \- |
| B | raw | \- | \- | \- | \- | \- | \- |
| B | gentle | \- | \- | \- | \- | \- | \- |
| B | strict | \- | \- | \- | \- | \- | \- |
| C | raw | \- | \- | \- | \- | \- | \- |
| C | gentle | \- | \- | \- | \- | \- | \- |
| C | strict | \- | \- | \- | \- | \- | \- |
| D | raw | \- | \- | \- | \- | \- | \- |
| D | gentle | \- | \- | \- | \- | \- | \- |
| D | strict | \- | \- | \- | \- | \- | \- |

## Assignment Analysis - Questions to answer

Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.

> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.

## AI Analysis - Pipeline Audit

This is an evaluation of the pipeline you generated at the beginning of the learning module. Provide full sentences and thoughtful rationale.

Model used:

Date generated:

Exact prompt:

Minimum one paragraph each.

> Three things it got right.

> Three things you don't understand and would want to learn more about before using. Or do you understand all of it? If so be ready to answer questions about it.

> How specifically would you assess the results of this pipeline for accuracy?

> What did the labs teach you that turned out to matter for evaluating the AI-generated code?

> What is the value of learning about a computational genomics task before using AI for it — or is there none?