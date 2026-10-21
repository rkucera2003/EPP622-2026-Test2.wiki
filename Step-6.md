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
#code for raw data
python3 evaluate_snps_v4.py \
    --truth truth_snps.vcf --calls attempt2_test2_data.raw.vcf.gz \
    --all-samples --tag strict --outdir outdir```
#code for gentle filter data
```

## Directory structure

From `this folder` that holds all my analysis, here is the directory structure (paste the output of: `tree .`):

```
#output of tree command:

```

### Results

| Sample | Filter | TP | FP | FN | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | raw | 4875 | 0 | 125 | 1.0 | .975 | 0.9873 |
| A | gentle | 4856 | 0 | 144 | 1.0 | .9712 | .9854 |
| A | strict | 4769 | 0 | 231 | 1.0 | .9538 | .9764 |
| B | raw | 4422 | 23 | 578 | .9948 | 0.8844 | 0.9364 |
| B | gentle | 4415 | 0 | 585 | 1.0 | .883 | .9379 |
| B | strict | 4345 | 0 | 655 | 1.0 | .869 | .9299 |
| C | raw | 4871 | 2 | 129 | 0.9996 | 0.9742 | 0.9867 |
| C | gentle | 4856 | 0 | 144 | 1.0 | .9712 | .9854 |
| C | strict | 4769 | 0 | 231 | 1.0 | .9538 | .9764 |
| D | raw | 4859 | 15 | 141 | .9969 | .9718 | .9842 |
| D | gentle | 4842 | 1 | 158 | .9998 | .9684 | .9838 |
| D | strict | 4758 | 0 | 242 | 1.0 | .9516 | .9752 |

## Assignment Analysis - Questions to answer

Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?

Samples A, C, and D had identical read counts, about 4.5x many reads as sample B. However, only sample A was without error. Sample B had low coverage but better quality than sample D and less adapter/polyG content that sample C. Each of these errors matter for SNP calling because low coverage, high adapter/polG content, and low quality can lower the confidence in a mutation being true. 

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.

Filtering is good to remove false positives from your dataset. However, if the filtering is too stringent it can remove true variants. This is shown in the above table, where false positives are eliminated when filtering gets more strict- but false negatives increase instead. Filtering is a good idea when the original data has errors in sequencing that cause false positives. Filtering is not beneficial when the raw data doesn't have false positives and may instead remove real variants.
> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.

FN 1: NC_001141.2:4,969-5,008
<img width="1273" height="678" alt="image" src="https://github.com/user-attachments/assets/ee07949b-6572-446c-9e40-88216cda8942" />



## AI Analysis - Pipeline Audit

This is an evaluation of the pipeline you generated at the beginning of the learning module. Provide full sentences and thoughtful rationale.

Model used: Claude Opus 5 (Anthropic)

Date generated: 2026-09-18 (UTC)

Exact prompt: "Ask an AI assistant of your choice to write you a complete short-read SNP
calling pipeline for a haploid fungal genome, starting from paired FASTQ and
ending at a filtered VCF. Do not edit it. Do not run it. Submit the raw
output verbatim, plus a note recording which model you used, the exact
prompt, and the date. Points for doing this are part of your final test."

Minimum one paragraph each.

> Three things it got right.
1. Trimmed polyG tail command was included in fastqc.
2. Had line with code to detect for adapter sequence in fastqc.
3. Only included base quality score 20 or higher in SNP calling.

> Three things you don't understand and would want to learn more about before using. Or do you understand all of it? If so be ready to answer questions about it.
1. What is gatk command?
2. What is --java-options flag?
3. What is log command?

> How specifically would you assess the results of this pipeline for accuracy?

I would run premade reads through the pipeline to verify it can call SNPs correctly in the right place. I would look at the bam and vcf files in IGV to see if called variants are correct. I could also compare raw files to filtered files and check FPs and FNs to see if it was too stringent or not enough.

> What did the labs teach you that turned out to matter for evaluating the AI-generated code?

Labs taught me that sequence quality and errors can affect SNPs called. It also showed me how to set parameters for calling SNPs in a gentle or stringent way. This could help me in the future evaluate whether AI code is producing correct results by comparing its variant calls to the truth set and looking at specific locations in IGV.

> What is the value of learning about a computational genomics task before using AI for it — or is there none?

Learning about a computational genomics task without using AI is valuable because it allows you to know whether other code and results are accurate rather than assuming they are correct. Understanding how sequencing quality, SNP calling, and filtering all lead to the result helps me recognize where errors could occur. AI can generate good code, but without the users foundational knowledge it is hard to know if the results can be trusted.