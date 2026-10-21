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
.
├── bcftools
│   ├── attempt_1
│   │   ├── MQ40DP10_filter_loop.txt
│   │   ├── Sample_A.filteredMQ40DP10.bcf
│   │   ├── Sample_A.filteredMQ40DP10.stats.txt
│   │   ├── Sample_A.pileup.bcf
│   │   ├── Sample_A.raw.bcf
│   │   ├── Sample_A.raw.bcf.csi
│   │   ├── Sample_A.raw.stats.txt
│   │   ├── Sample_A.sorted.bam -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bwamem2/Sample_A.sorted.bam
│   │   ├── Sample_A.sorted.bam.bai -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bwamem2/Sample_A.sorted.bam.bai
│   │   ├── Sample_B.filteredMQ40DP10.bcf
│   │   ├── Sample_B.filteredMQ40DP10.stats.txt
│   │   ├── Sample_B.pileup.bcf
│   │   ├── Sample_B.raw.bcf
│   │   ├── Sample_B.raw.bcf.csi
│   │   ├── Sample_B.raw.stats.txt
│   │   ├── Sample_B.sorted.bam -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bwamem2/Sample_B.sorted.bam
│   │   ├── Sample_B.sorted.bam.bai -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bwamem2/Sample_B.sorted.bam.bai
│   │   ├── Sample_C.filteredMQ40DP10.bcf
│   │   ├── Sample_C.filteredMQ40DP10.stats.txt
│   │   ├── Sample_C.pileup.bcf
│   │   ├── Sample_C.raw.bcf
│   │   ├── Sample_C.raw.bcf.csi
│   │   ├── Sample_C.raw.stats.txt
│   │   ├── Sample_C.sorted.bam -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bwamem2/Sample_C.sorted.bam
│   │   ├── Sample_C.sorted.bam.bai -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bwamem2/Sample_C.sorted.bam.bai
│   │   ├── Sample_D.filteredMQ40DP10.bcf
│   │   ├── Sample_D.filteredMQ40DP10.stats.txt
│   │   ├── Sample_D.pileup.bcf
│   │   ├── Sample_D.raw.bcf
│   │   ├── Sample_D.raw.bcf.csi
│   │   ├── Sample_D.raw.stats.txt
│   │   ├── Sample_D.sorted.bam -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bwamem2/Sample_D.sorted.bam
│   │   ├── Sample_D.sorted.bam.bai -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bwamem2/Sample_D.sorted.bam.bai
│   │   ├── bSample_A.filteredMQ40DP10Biallelic.stats.txt
│   │   ├── bSample_A.filteredMQ40DP10Biallelic.vcf.gz
│   │   ├── bSample_B.filteredMQ40DP10Biallelic.stats.txt
│   │   ├── bSample_B.filteredMQ40DP10Biallelic.vcf.gz
│   │   ├── bSample_C.filteredMQ40DP10Biallelic.stats.txt
│   │   ├── bSample_C.filteredMQ40DP10Biallelic.vcf.gz
│   │   ├── bSample_D.filteredMQ40DP10Biallelic.stats.txt
│   │   ├── bSample_D.filteredMQ40DP10Biallelic.vcf.gz
│   │   ├── bam_list.txt
│   │   ├── bcf_biallelic_snps.txt
│   │   ├── bcf_call_loop2
│   │   ├── bcf_look_loop.txt
│   │   ├── bcf_loop.txt
│   │   ├── filter_loop.txt
│   │   ├── index_region_view_loop.txt
│   │   ├── run_snp_calling
│   │   ├── stats_loop.txt
│   │   ├── test2_data.filteredMQ40DP10.stats.txt
│   │   ├── test2_data.filteredMQ40DP10.vcf.gz
│   │   ├── test2_data.raw.stats.txt
│   │   └── test2_data.raw.vcf.gz
│   ├── attempt_2
│   │   ├── Sample_B.sorted.bam -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bwamem2/Sample_B.sorted.bam
│   │   ├── Sample_B.sorted.bam.bai -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/bwamem2/Sample_B.sorted.bam.bai
│   │   ├── attempt2_SNP_calling.txt
│   │   ├── attempt2_test2_data.filteredQUAL20DP5.stats.txt
│   │   ├── attempt2_test2_data.filteredQUAL20DP5.vcf.gz
│   │   ├── attempt2_test2_data.raw.stats.txt
│   │   ├── attempt2_test2_data.raw.vcf.gz
│   │   ├── bam_list.txt
│   │   ├── error
│   │   │   ├── Sample_A.filteredMQ20DP5.stats.txt
│   │   │   ├── Sample_B.filteredMQ20DP5.stats.txt
│   │   │   ├── Sample_C.filteredMQ20DP5.stats.txt
│   │   │   ├── Sample_D.filteredMQ20DP5.stats.txt
│   │   │   ├── attempt2_test2_data.filteredMQ20DP5.stats.txt
│   │   │   ├── attempt2_test2_data.filteredMQ20DP5.vcf.gz
│   │   │   ├── filteredMQ20DP5_loop.txt
│   │   │   ├── module2_data.filteredMQ40DP10.stats.txt
│   │   │   ├── module2_data.raw.stats.txt
│   │   │   └── retry
│   │   ├── evaluate_snps_v4.py -> /lustre/isaac24/proj/UTK0505/test2/check/evaluate_snps_v4.py
│   │   ├── gentle_filter_retry.txt
│   │   ├── gentle_truth_eval_output
│   │   │   ├── Sample_A_strict_false_negatives.tsv
│   │   │   ├── Sample_A_strict_false_positives.tsv
│   │   │   ├── Sample_A_strict_genotype_confusion.tsv
│   │   │   ├── Sample_B_strict_false_negatives.tsv
│   │   │   ├── Sample_B_strict_false_positives.tsv
│   │   │   ├── Sample_B_strict_genotype_confusion.tsv
│   │   │   ├── Sample_C_strict_false_negatives.tsv
│   │   │   ├── Sample_C_strict_false_positives.tsv
│   │   │   ├── Sample_C_strict_genotype_confusion.tsv
│   │   │   ├── Sample_D_strict_false_negatives.tsv
│   │   │   ├── Sample_D_strict_false_positives.tsv
│   │   │   ├── Sample_D_strict_genotype_confusion.tsv
│   │   │   └── summary_all_runs.tsv
│   │   ├── gentle_truth_set.txt
│   │   ├── raw_truth_eval_output
│   │   │   ├── Sample_A_strict_false_negatives.tsv
│   │   │   ├── Sample_A_strict_false_positives.tsv
│   │   │   ├── Sample_A_strict_genotype_confusion.tsv
│   │   │   ├── Sample_B_strict_false_negatives.tsv
│   │   │   ├── Sample_B_strict_false_positives.tsv
│   │   │   ├── Sample_B_strict_genotype_confusion.tsv
│   │   │   ├── Sample_C_strict_false_negatives.tsv
│   │   │   ├── Sample_C_strict_false_positives.tsv
│   │   │   ├── Sample_C_strict_genotype_confusion.tsv
│   │   │   ├── Sample_D_strict_false_negatives.tsv
│   │   │   ├── Sample_D_strict_false_positives.tsv
│   │   │   ├── Sample_D_strict_genotype_confusion.tsv
│   │   │   └── summary_all_runs.tsv
│   │   ├── raw_truth_set.txt
│   │   └── truth_snps.vcf -> /lustre/isaac24/proj/UTK0505/test2/check/truth_snps.vcf
│   └── attempt_3
│       ├── a3_test2_data.filteredQUAL30MQ40DP10.stats.txt
│       ├── a3_test2_data.filteredQUAL30MQ40DP10.vcf.gz
│       ├── a3_test2_data.raw.stats.txt
│       ├── a3_test2_data.raw.vcf.gz
│       ├── attempt3_SNP_calling.txt
│       ├── bam_list.txt
│       ├── evaluate_snps_v4.py -> /lustre/isaac24/proj/UTK0505/rkucera/test2/check/evaluate_snps_v4.py
│       ├── stringent_filtering.txt
│       ├── stringent_truth_eval_output
│       │   ├── Sample_A_strict_false_negatives.tsv
│       │   ├── Sample_A_strict_false_positives.tsv
│       │   ├── Sample_A_strict_genotype_confusion.tsv
│       │   ├── Sample_B_strict_false_negatives.tsv
│       │   ├── Sample_B_strict_false_positives.tsv
│       │   ├── Sample_B_strict_genotype_confusion.tsv
│       │   ├── Sample_C_strict_false_negatives.tsv
│       │   ├── Sample_C_strict_false_positives.tsv
│       │   ├── Sample_C_strict_genotype_confusion.tsv
│       │   ├── Sample_D_strict_false_negatives.tsv
│       │   ├── Sample_D_strict_false_positives.tsv
│       │   ├── Sample_D_strict_genotype_confusion.tsv
│       │   └── summary_all_runs.tsv
│       ├── stringent_truth_set.txt
│       └── truth_snps.vcf -> /lustre/isaac24/proj/UTK0505/rkucera/test2/check/truth_snps.vcf
├── bwamem2
│   ├── Sample_A.coverage.txt
│   ├── Sample_A.flagstat.txt
│   ├── Sample_A.sorted.bam
│   ├── Sample_A.sorted.bam.bai
│   ├── Sample_A.stats.txt
│   ├── Sample_A_R1.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastp/Sample_A_R1.trimmed.fastq.gz
│   ├── Sample_A_R2.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastp/Sample_A_R2.trimmed.fastq.gz
│   ├── Sample_B.coverage.txt
│   ├── Sample_B.flagstat.txt
│   ├── Sample_B.sorted.bam
│   ├── Sample_B.sorted.bam.bai
│   ├── Sample_B.stats.txt
│   ├── Sample_B_R1.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastp/Sample_B_R1.trimmed.fastq.gz
│   ├── Sample_B_R2.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastp/Sample_B_R2.trimmed.fastq.gz
│   ├── Sample_C.coverage.txt
│   ├── Sample_C.flagstat.txt
│   ├── Sample_C.sorted.bam
│   ├── Sample_C.sorted.bam.bai
│   ├── Sample_C.stats.txt
│   ├── Sample_C_R1.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastp/Sample_C_R1.trimmed.fastq.gz
│   ├── Sample_C_R2.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastp/Sample_C_R2.trimmed.fastq.gz
│   ├── Sample_D.coverage.txt
│   ├── Sample_D.flagstat.txt
│   ├── Sample_D.sorted.bam
│   ├── Sample_D.sorted.bam.bai
│   ├── Sample_D.stats.txt
│   ├── Sample_D_R1.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastp/Sample_D_R1.trimmed.fastq.gz
│   ├── Sample_D_R2.trimmed.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/analyses/fastp/Sample_D_R2.trimmed.fastq.gz
│   ├── bwa_loop
│   ├── multiqc_data
│   │   ├── llms-full.txt
│   │   ├── multiqc.log
│   │   ├── multiqc.parquet
│   │   ├── multiqc_citations.txt
│   │   ├── multiqc_data.json
│   │   ├── multiqc_general_stats.txt
│   │   ├── multiqc_samtools_coverage.txt
│   │   ├── multiqc_samtools_flagstat.txt
│   │   ├── multiqc_samtools_stats.txt
│   │   ├── multiqc_software_versions.txt
│   │   ├── multiqc_sources.txt
│   │   ├── samtools-coverage-table.txt
│   │   ├── samtools-coverage_BQ.txt
│   │   ├── samtools-coverage_Bases.txt
│   │   ├── samtools-coverage_Coverage.txt
│   │   ├── samtools-coverage_MQ.txt
│   │   ├── samtools-coverage_Mean_depth.txt
│   │   ├── samtools-coverage_Reads.txt
│   │   ├── samtools-flagstat-pct-table.txt
│   │   ├── samtools-flagstat-table.txt
│   │   ├── samtools-stats-dp.txt
│   │   ├── samtools_alignment_plot.txt
│   │   └── samtools_insert_size.txt
│   ├── multiqc_report.html
│   ├── sacCer3.fa -> /lustre/isaac24/proj/UTK0505/rkucera/test2/ref/sacCer3.fa
│   ├── sacCer3.fa.0123
│   ├── sacCer3.fa.amb
│   ├── sacCer3.fa.ann
│   ├── sacCer3.fa.bwt.2bit.64
│   ├── sacCer3.fa.pac
│   └── stats.loop.txt
├── fastp
│   ├── Sample_A.fastp.html
│   ├── Sample_A.fastp.json
│   ├── Sample_A_R1.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/reads/Sample_A_R1.fastq.gz
│   ├── Sample_A_R1.trimmed.fastq.gz
│   ├── Sample_A_R2.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/reads/Sample_A_R2.fastq.gz
│   ├── Sample_A_R2.trimmed.fastq.gz
│   ├── Sample_B.fastp.html
│   ├── Sample_B.fastp.json
│   ├── Sample_B_R1.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/reads/Sample_B_R1.fastq.gz
│   ├── Sample_B_R1.trimmed.fastq.gz
│   ├── Sample_B_R2.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/reads/Sample_B_R2.fastq.gz
│   ├── Sample_B_R2.trimmed.fastq.gz
│   ├── Sample_C.fastp.html
│   ├── Sample_C.fastp.json
│   ├── Sample_C_R1.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/reads/Sample_C_R1.fastq.gz
│   ├── Sample_C_R1.trimmed.fastq.gz
│   ├── Sample_C_R2.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/reads/Sample_C_R2.fastq.gz
│   ├── Sample_C_R2.trimmed.fastq.gz
│   ├── Sample_D.fastp.html
│   ├── Sample_D.fastp.json
│   ├── Sample_D_R1.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/reads/Sample_D_R1.fastq.gz
│   ├── Sample_D_R1.trimmed.fastq.gz
│   ├── Sample_D_R2.fastq.gz -> /lustre/isaac24/proj/UTK0505/rkucera/test2/reads/Sample_D_R2.fastq.gz
│   ├── Sample_D_R2.trimmed.fastq.gz
│   ├── fastp_loop.txt
│   ├── fastp_multiqc_report.html
│   └── fastp_multiqc_report_data
│       ├── fastp-insert-size-plot.txt
│       ├── fastp-seq-content-gc-plot_Read_1_After_filtering.txt
│       ├── fastp-seq-content-gc-plot_Read_1_Before_filtering.txt
│       ├── fastp-seq-content-gc-plot_Read_2_After_filtering.txt
│       ├── fastp-seq-content-gc-plot_Read_2_Before_filtering.txt
│       ├── fastp-seq-content-n-plot_Read_1_After_filtering.txt
│       ├── fastp-seq-content-n-plot_Read_1_Before_filtering.txt
│       ├── fastp-seq-content-n-plot_Read_2_After_filtering.txt
│       ├── fastp-seq-content-n-plot_Read_2_Before_filtering.txt
│       ├── fastp-seq-quality-plot_Read_1_After_filtering.txt
│       ├── fastp-seq-quality-plot_Read_1_Before_filtering.txt
│       ├── fastp-seq-quality-plot_Read_2_After_filtering.txt
│       ├── fastp-seq-quality-plot_Read_2_Before_filtering.txt
│       ├── fastp_filtered_reads_plot.txt
│       ├── llms-full.txt
│       ├── multiqc.log
│       ├── multiqc.parquet
│       ├── multiqc_citations.txt
│       ├── multiqc_data.json
│       ├── multiqc_fastp.txt
│       ├── multiqc_general_stats.txt
│       ├── multiqc_software_versions.txt
│       └── multiqc_sources.txt
├── fastqc
│   ├── Sample_A_R1_fastqc.html
│   ├── Sample_A_R1_fastqc.zip
│   ├── Sample_A_R2_fastqc.html
│   ├── Sample_A_R2_fastqc.zip
│   ├── Sample_B_R1_fastqc.html
│   ├── Sample_B_R1_fastqc.zip
│   ├── Sample_B_R2_fastqc.html
│   ├── Sample_B_R2_fastqc.zip
│   ├── Sample_C_R1_fastqc.html
│   ├── Sample_C_R1_fastqc.zip
│   ├── Sample_C_R2_fastqc.html
│   ├── Sample_C_R2_fastqc.zip
│   ├── Sample_D_R1_fastqc.html
│   ├── Sample_D_R1_fastqc.zip
│   ├── Sample_D_R2_fastqc.html
│   ├── Sample_D_R2_fastqc.zip
│   ├── fast_qc_loop.txt
│   ├── multiqc_data
│   │   ├── fastqc-status-check-heatmap.txt
│   │   ├── fastqc_adapter_content_plot.txt
│   │   ├── fastqc_overrepresented_sequences_plot.txt
│   │   ├── fastqc_per_base_n_content_plot.txt
│   │   ├── fastqc_per_base_sequence_quality_plot.txt
│   │   ├── fastqc_per_sequence_gc_content_plot_Counts.txt
│   │   ├── fastqc_per_sequence_gc_content_plot_Percentages.txt
│   │   ├── fastqc_per_sequence_quality_scores_plot.txt
│   │   ├── fastqc_sequence_counts_plot.txt
│   │   ├── fastqc_sequence_duplication_levels_plot.txt
│   │   ├── fastqc_top_overrepresented_sequences_table.txt
│   │   ├── llms-full.txt
│   │   ├── multiqc.log
│   │   ├── multiqc.parquet
│   │   ├── multiqc_citations.txt
│   │   ├── multiqc_data.json
│   │   ├── multiqc_fastqc.txt
│   │   ├── multiqc_general_stats.txt
│   │   ├── multiqc_software_versions.txt
│   │   └── multiqc_sources.txt
│   └── multiqc_report.html
└── test2_vcf_results_plots
    ├── plot_VCF_stats.py
    ├── test2_data.filteredMQ40DP10.vcf.gz
    └── vcf_metrics
        ├── all_vcf_metric_summary_stats.tsv
        └── test2_data.filteredMQ40DP10
            ├── test2_data.filteredMQ40DP10.sample_metric_distributions.png
            ├── test2_data.filteredMQ40DP10.site_metric_distributions.png
            └── test2_data.filteredMQ40DP10.vcf_metric_summary_stats.tsv

17 directories, 279 files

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