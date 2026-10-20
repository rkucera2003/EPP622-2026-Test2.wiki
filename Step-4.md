## Step 4: Variant Calling (bcftools mpileup + call)

### Commands

Comments 

```bash
# run SNP calling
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

bcftools stats report path and name: `___/lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bcftools/attempt_2/attempt2_test2_data.raw.stats.txt____`