## Contents

1. [Introduction](#introduction)
2. [Human Germline WGS](#human-germline-wgs)
3. [Human Tumour-Normal WGS](#human-tumour-normal-wgs)
4. [Bacteria WGS](#bacteria-wgs)

## Introduction

This section contains example pipelines (FASTQ to VCF) for typical use-cases. Although they will likely serve most uses well, they are not intended to be the final word, so please pay attention to the discussion and caveats section in each example.

In addition to octopus, these examples will make use of the following software tools:

* [samtools](http://samtools.sourceforge.net) (version 1.7)
* [BWA](http://bio-bwa.sourceforge.net) (versio 0.7.17-r1188)
* [RTG Tools](https://www.realtimegenomics.com/products/rtg-tools) (version 3.8.4)
* [IGV](http://software.broadinstitute.org/software/igv/) (version 2.4.9)

## Human Germline WGS

This case study looks at whole-genome germline variant calling in a single individual (NA12878).

### Download data files

First download raw reads from the Illumina platinum genomes project for individual NA12878:

```shell
$ mkdir ~/fastq && cd ~/fastq
$ wget https://storage.googleapis.com/genomics-public-data/platinum-genomes/fastq/ERR194147_1.fastq.gz
$ wget https://storage.googleapis.com/genomics-public-data/platinum-genomes/fastq/ERR194147_2.fastq.gz
```

Next download a copy of the human reference sequence. In this example we use GRCh37 plus a decoy contig (recommended). If you prefer to use GRCh38, be sure to get a copy without alternative contigs or patches (but with a decoy contig), such as the one available [here](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/GCA_000001405.15_GRCh38_no_alt_plus_hs38d1_analysis_set.fna.gz).

```shell
$ mkdir ~/reference && cd ~/reference
$ wget ftp://ftp-$ trace.ncbi.nih.gov/1000genomes/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz && gzip -d hs37d5.fa.gz
```

To evaluate our calls we need a truth set. We use the Genome In a Bottle (GIAB) version 3.3.2 high confidence calls for NA12878 (HG001):

```shell
$ mkdir ~/vcf/giab && cd ~/vcf/giab
$ wget ftp://ftp-trace.ncbi.nlm.nih.gov//giab/ftp/release/NA12878_HG001/NISTv3.3.2/GRCh37
```

### Map reads to reference genome

First we need to index the reference sequence:

```shell
$ cd ~/reference
$ samtools faidx hs37d5.fa
$ bwa index hs37d5.fa
```

Then map our reads to the reference:

```shell
$ mkdir ~/bam 
$ bwa mem -t 15 -R "@RG\tID:1\tSM:NA12878\tLB:platinum\tPU:illumina" \
      ~/reference/hs37d5.fa \
      ~/fastq/ERR194147_1.fastq.gz ~/fastq/ERR194147_2.fastq.gz \
      | samtools view -bh | samtools sort -@ 5 -o ~/bam/NA12878.platinum.b37.bam -
$ samtools index ~/bam/NA12878.platinum.b37.bam
```

This should take a few hours.

### Call variants

We do not recommend pre-processing the raw BWA alignments (e.g. duplicate marking, or base quality score recalibration) as we do not find this provides consistent  improvements in accuracy, and tends to slow down calling as pre-processed reads files can be larger than the originals. As this is human data, the default arguments for octopus should work well. We restrict calling to the autosomes plus X as these are the only contigs present in the validation sets. We also request a 'legacy' VCF file to use for benchmarking (see section on octopus's default VCF format).

```shell
$ octopus -R ~/reference/hs37d5.fa \
     -I ~/bam/NA12878.platinum.b37.bam \
     -o ~/vcf/NA12878.platinum.b37.octopus.vcf.gz \
     -T 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 X \
     --threads 15 --legacy
```

### Evaluate variant calls

Finally, we will evaluate our calls with RTG Tools `vcfeval`. This command requires the reference sequence to be preprocessed:

```shell
$ ~/tools/rtgtools/rtg format -o ~/reference/hs37d5_sdf ~/reference/hs37d5.fa
```

Then run vcfeval:

```shell
$ rtg vcfeval -t ~/reference/hs37d5_sdf \
             -b ~/vcf/giab/HG001_GRCh37_truth.vcf.gz \
             --evaluation-regions ~/vcf/giab/HG001_GRCh37_hiconf.bed \
             -c ~/vcf/NA12878.platinum.b37.octopus.legacy.vcf.gz \
             -o ~/eval/NA12878.platinum.b37.octopus.eval \
             --ref-overlap -f QUAL
```

We see the following results:

```shell
Threshold  True-pos-baseline  True-pos-call  False-pos  False-neg  Precision  Sensitivity  F-measure
----------------------------------------------------------------------------------------------------
   19.470            3678469        3699288       7611      12392     0.9979       0.9966     0.9973
     None            3679800        3700790       9280      11061     0.9975       0.9970     0.9973
```

## Human Tumour-Normal WGS

## Bacteria WGS

This case study looks at whole genome bacteria (E.coli) variant calling.

### Download data files

We're going to use the E.coli reference sequence **NC_012967.1**:

1. Follow [this](https://www.ncbi.nlm.nih.gov/nuccore/NC_012967.1?report=fasta) link to NCBI.
2. Click on **send to** in the top right corner of the page and select **File** as the **Destination**. Make sure the format is **FASTA** and click **Create file**.
3. Rename the resulting file **sequence.fasta.txt** to **NC_012967.fasta** and move to `~/reference`.

Next we will download some Illumina resequencing data generated by [Barrick et al.](https://www.nature.com/articles/nature08480):

```shell
$ mkdir ~/fastq && cd ~/fastq
$ wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR030/SRR030257/SRR030257_1.fastq.gz
$ wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR030/SRR030257/SRR030257_2.fastq.gz
```

### Map reads to reference genome

First we need to index the reference sequence:

```shell
$ cd ~/reference
$ samtools faidx NC_012967.fasta
$ bwa index NC_012967.fasta
```

Then map our reads to the reference:

```shell
$ mkdir ~/bam 
$ bwa mem -R "@RG\tID:1\tSM:SRR030257\tLB:barrick\tPU:illumina" \
      ~/reference/NC_012967.fasta \
      ~/fastq/SRR030257_1.fastq.gz ~/fastq/SRR030257_2.fastq.gz \
      | samtools view -bh | samtools sort -o ~/bam/SRR030257.barrick.NC_012967.1.bam -
$ samtools index ~/bam/SRR030257.barrick.NC_012967.1.bam
```

This should complete in a few minutes.

### Call variants

We do not recommend any other input pre-processing, so we can get straight to calling variants:

```shell
$ octopus -R ~/reference/NC_012967.fasta \
     -I ~/bam/SRR030257.barrick.NC_012967.1.bam \
     -o ~/vcf/SRR030257.barrick.NC_012967.1.octopus.vcf \
     -P 1 --model-posterior yes \
     --bamout ~/eval/SRR030257.barrick.NC_012967.1.octopus.bam
```

This should take a couple of minutes to complete. The option `-P` is short for `--organism-ploidy`, so `-P 1` tells octopus to assume the input is haploid. The `--model-posterior yes` forces model evaluation at every call site. This will be useful for filtering our calls as it indicates if our haploid assumption is violated. We have also requested octopus produce a realigned bamfile with the `--bamout` option which will be useful for evaluation.

### Evaluate variant calls

We don't have any gold-standard data to compare with, so we are just going to check the calls manually for likely false positives. We find there are 40 variants in the VCF file, 3 of which have been filtered. Since there are not many calls, we can just load the realigned BAM file produced by octopus and take a look at the realignments for each variant.

Of the `PASS`ing calls, we are a little suspicious of three of them:

```shell
NC_012967.1	2054876	.	A	G	347.17	PASS	AC=1;AN=1;BQ=28;DP=14;MP=68.24;MQ=35;MQ0=0;NS=1;SB=1
NC_012967.1	2054924	.	G	A	116.1	PASS	AC=1;AN=1;BQ=27;DP=8;MP=67.25;MQ=34;MQ0=0;NS=1;SB=1
NC_012967.1	2054942	.	T	G	61.58	PASS	AC=1;AN=1;BQ=29;DP=4;MP=67.25;MQ=34;MQ0=0;NS=1;SB=1
```

Although the reads are of high quality, and the high `MP` value indicates the haploid model assumption fits the data, the mapping quality of these reads is a little low. Octopus' default filter only fails calls with `MQ<10`, so these calls are some way off triggering that filter. These variants may warrant further investigation, so it is a good that octopus has assigned them a relatively low `QUAL` score.

Of the three failing variants, the one filtered `MP` is most interesting, and appears to have been called due to inclusion of new sequence. This variant highlights one of the limitations of octopus, in that it cannot identify generic 'break points'.