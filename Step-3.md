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
