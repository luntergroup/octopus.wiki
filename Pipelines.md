This section contains example pipelines (FASTQ to VCF) for typical use-cases. Although they will likely serve most uses well, they are not intended to be the final word, so please pay attention to the discussion and caveats section in each example.

In addition to octopus, these examples will make use of the following software tools:

* [samtools](http://samtools.sourceforge.net) (version 1.7)
* [BWA](http://bio-bwa.sourceforge.net) (versio 0.7.17-r1188)
* [RTG Tools](https://www.realtimegenomics.com/products/rtg-tools) (version 3.8.4)

## Contents

1. [Human Germline WGS](#human-germline-wgs)
2. [Human Tumour-Normal WGS](#human-tumour-normal-wgs)
3. [Bacteria WGS](#bacteria-wgs)

## Human Germline WGS

This case study looks at whole-genome germline variant calling in a single individual (NA12878).

### Download data files

First download raw reads from the Illumina platinum genomes project for individual NA12878:

```
mkdir ~/fastq && cd ~/fastq
wget https://storage.googleapis.com/genomics-public-data/platinum-genomes/fastq/ERR194147_1.fastq.gz
wget https://storage.googleapis.com/genomics-public-data/platinum-genomes/fastq/ERR194147_2.fastq.gz
```

Next download a copy of the human reference sequence. In this example we use GRCh37 plus a decoy contig (recommended). If you prefer to use GRCh38, be sure to get a copy without alternative contigs or patches (but with a decoy contig), such as the one available [here](ftp://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/GCA_000001405.15_GRCh38_no_alt_plus_hs38d1_analysis_set.fna.gz).

```
mkdir ~/reference && cd ~/reference
wget ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz && gzip -d hs37d5.fa.gz
```

To evaluate our calls we need a truth set. We use the Genome In a Bottle (GIAB) version 3.3.2 high confidence calls for NA12878 (HG001):

```
mkdir ~/vcf/giab && cd ~/vcf/giab
wget ftp://ftp-trace.ncbi.nlm.nih.gov//giab/ftp/release/NA12878_HG001/NISTv3.3.2/GRCh37
```

### Map reads to reference genome

First we need to index the reference sequence:

```
cd ~/reference
samtools faidx hs37d5.fa
bwa index hs37d5.fa
```

Then map our reads to the reference:

```
mkdir ~/bam 
bwa mem -t 15 -R "@RG\tID:NA12878\tSM:NA12878\tLB:platinum\tPU:illumina" \
    ~/reference/hs37d5.fa \
    ~/fastq/ERR194147_1.fastq.gz ~/fastq/ERR194147_2.fastq.gz \
    | samtools view -bh \
    | samtools sort -@ 5 -o ~/bam/NA12878.platinum.b37.bam -
samtools index ~/bam/NA12878.platinum.b37.bam
rm ~/bam/NA12878.platinum.b37.unsorted.bam
```

### Call variants

We do not recommend pre-processing the raw BWA alignments (e.g. duplicate marking, or base quality score recalibration) as we do not find this provides consistent  improvements in accuracy, and tends to slow down calling as pre-processed reads files are often considerably larger than the originals. As this is human data, the default arguments for octopus should work well. We restrict calling to the autosomes plus X as these are the only contigs present in the validation sets. We also request a 'legacy' VCF file to use for benchmarking (see section on octopus's default VCF format).

```
octopus -R ~/reference/hs37d5.fa \
    -I ~/bam/NA12878.platinum.b37.bam \
    -o ~/vcf/NA12878.platinum.b37.octopus.vcf.gz \
    -T 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 X \
    --threads 15 --legacy
```

### Evaluate variant calls

Finally, we will evaluate our calls with RTG Tools `vcfeval`. This command requires the reference sequence to be preprocessed:

```
~/tools/rtgtools/rtg format -o ~/reference/hs37d5_sdf ~/reference/hs37d5.fa
```

Then run vcfeval:

```
rtg vcfeval -t ~/reference/hs37d5_sdf \
            -b ~/vcf/giab/HG001_GRCh37_truth.vcf.gz \
            --evaluation-regions ~/vcf/giab/HG001_GRCh37_hiconf.bed \
            -c ~/vcf/NA12878.platinum.b37.octopus.legacy.vcf.gz \
            -o ~/benchmarks/NA12878.platinum.b37.octopus.eval \
            --ref-overlap -f QUAL
```

We see the following results:

```
Threshold  True-pos-baseline  True-pos-call  False-pos  False-neg  Precision  Sensitivity  F-measure
----------------------------------------------------------------------------------------------------
   19.470            3678469        3699288       7611      12392     0.9979       0.9966     0.9973
     None            3679800        3700790       9280      11061     0.9975       0.9970     0.9973
```

## Human Tumour-Normal WGS

## Bacteria WGS
