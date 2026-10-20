## Step 5: Filtering (bcftools filter)

### Commands

I am going to try a gentle filtering and more stingent filtering. (WARNING: These are different filters than what we have seen in class.)

Gentle: exclude variants with a QUAL less than 20 or less than 5 total read depth across all samples.

Stringent: exclude variants with a QUAL less than 30 or less than 10 total read depth across all samples or a site level mapping quality (root mean square) of less than 40

```bash
#filtering gentle

bcftools stats  attempt2_test2_data.raw.vcf.gz > attempt2_test2_data.raw.stats.txt
bcftools filter -i 'TYPE="snp" & QUAL>=20 & FORMAT/DP>=5' -o attempt2_test2_data.filteredQUAL20DP5.vcf.gz attempt2_test2_data.raw.vcf.gz



#filtering stringent

bcftools stats  a3_test2_data.raw.vcf.gz > a3_test2_data.raw.stats.txt
bcftools filter -i 'TYPE="snp" & QUAL>=30 & INFO/MQ>=40 & FORMAT/DP>=10' --threads 32 -o a3_test2_data.filteredQUAL30MQ40DP10.vcf.gz a3_test2_data.raw.vcf.gz

```

```bash
# bcftools stats on gentle
bcftools stats attempt2_test2_data.filteredQUAL20DP5.vcf.gz > attempt2_test2_data.filteredQUAL20DP5.stats.txt

# bcftools stats on stringent
bcftools stats a3_test2_data.filteredQUAL30MQ40DP10.vcf.gz > a3_test2_data.filteredQUAL30MQ40DP10.stats.txt
```

### Results

bcftools stats report path and name for gentle filtering: `___/lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bcftools/attempt_2/attempt2_test2_data.filteredQUAL20DP5.stats.txt
____`

bcftools stats report path and name: for stringent filtering: `___/lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bcftools/attempt_3/a3_test2_data.filteredQUAL30MQ40DP10.stats.txt____`

| VCF | number of SNPs |
| --- | --- |
| raw | 4920 |
| gentle | 4860 |
| stringent | 4771 |
