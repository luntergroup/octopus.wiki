This case study shows how to accurately call and evaluate low frequency somatic mutations in high-depth UMI-tagged sequencing data. We are going to use data used in the [bcbio low-frequency somatic validations](https://github.com/bcbio/bcbio_validations/tree/master/somatic-lowfreq).

### Download data files

We will use the [min-reads 2](https://github.com/bcbio/bcbio_validations/tree/master/somatic-lowfreq#min-reads-2) variant of sample N0261. The BAM and BAM index files are available on Google Storage:

```shell
$ mkdir bam && cd bam
$ wget https://storage.googleapis.com/bcbiodata/validate/smcounter2/N0261-sort-cumi.bam
$ wget https://storage.googleapis.com/bcbiodata/validate/smcounter2/N0261-sort-cumi.bam.bai
```

We also need the reference sequence that is compatible with these BAM files, we will use hs37d5:

```shell
$ mkdir reference && cd reference
$ wget ftp://ftp-$ trace.ncbi.nih.gov/1000genomes/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz && gzip -d hs37d5.fa.gz
$ samtools faidx hs37d5.fa
```

Finally we need the truth sets for the sample. The truth sets are [available in CSV format](https://www.biorxiv.org/highwire/filestream/86698/field_highwire_adjunct_files/1/281659-2.xlsx) from the [smCounter2 BioRxiv webpage](https://www.biorxiv.org/content/early/2018/03/14/281659). However, we need truth sets in VCF format in order to compare our calls. [Here](resources/N0261-sort-cumi.truth.vcf.gz) is a VCF file that I made from the truth CSV file.

We will need to index this VCF for use with RTG Tools:

```shell
$ tabix N0261.b37.truth.vcf.gz
```

### Call variants

Since the reads were already mapped for us, we can get straight to variant calling. Since this is tumour data, we will be using the [cancer calling model](https://github.com/luntergroup/octopus/wiki/Calling-models:-Cancer).

The default setting for Octopus are not ideal for detection of ultra-low frequency variation in targeted high-depth data. There are a few reasons for this:

* Regions with coverage above 1000x will be downsampled with default settings. For typical sequencing assays, very high read depths are indicative of mapping errors and can cause performance issues. However, doing this here would severely limit our power to detect low-frequency variation.
* The default read pre-processing will throw away duplicate reads (marked internally by Octopus) and mask overlapping parts of read templates. Duplicates and overlapping read templates are usually a sign of amplification or sequencing errors in whole-genome sequencing data, but we expect these cases to occur often in capture sequencing.
* The default settings are intended for calling somatic variation with frequency greater than 1% since this is the limit of what is achievable using typical tumour sequencing depths (<100x).

Octopus comes bundled with a pre-written [configuration file for UMI-type tumour sequencing data](https://github.com/luntergroup/octopus/blob/develop/configs/UMI.config) that is designed to address these issues. Explanations for the various parameter settings are given in the config file. We will use that config file to call variants in our sample:

```shell
$ octopus \
    --config configs/UMI.config \
    -R reference/hs37d5.fa \
    -I bam/N0261-sort-cumi.bam \
    -o vcf/octopus.N0261-sort-cumi.vcf.gz \
    --split-bamout eval/evidence/octopus.N0261-sort-cumi \
    --threads 5 \
    --target-working-memory 40g
```

We have also requested [split evidence BAMs](https://github.com/luntergroup/octopus/wiki/How-to:-Make-evidence-BAMs), which would help us to validate calls if we didn't know the truth, and to help understand any false positive calls in our case. Other things that we could consider include: 

* If target capture regions are known, we could also supply these with the [`--regions` or `--regions-file` options](https://github.com/luntergroup/octopus/wiki/How-to:-Call-targeted-regions). 
* We have requested germline and somatic mutations, however we could request somatic calls only with the `--somatics-only` option. 

### Evaluate variant calls

We will evaluate our calls with [RTG Tools vcfeval](https://www.biorxiv.org/content/biorxiv/early/2015/08/03/023754.full.pdf). vcfeval currently only supports haploid and diploid genotype comparisons, but [Octopus reports somatic calls as triploid or higher](https://github.com/luntergroup/octopus/wiki/Calling-models:-Cancer#vcf-output) (assuming diploid germline). Therefore, to use vcfeval we need to make Octopus' VCF output diploid. Here's a simple Python script to convert an Octopus VCF with somatic mutations into a format vcfeval can use:

<details>
<summary>octopus_to_rtg.py</summary>

```python
#!/usr/bin/env python3

import argparse
import pysam as ps
from subprocess import call

def is_indexable(vcf_name):
    return vcf_name.endswith('.gz')

def try_index(vcf_name):
    if is_indexable(vcf_name):
        call(['tabix', vcf_name])

def prepare_octopus_vcf_for_rtg(in_vcf_name, out_vcf_name, tumour_sample=None, somatics_only=False):
    """"
    Octopus reports non-diploid genotypes for somatic variants.
    """
    in_vcf = ps.VariantFile(in_vcf_name)
    if tumour_sample is None:
        if len(in_vcf.header.samples) > 1:
            print("VCF contains multiple samples, must specify a tumour sample")
        else:
            tumour_sample = in_vcf.header.samples[0]
    
    out_vcf = ps.VariantFile(out_vcf_name, 'w', header=in_vcf.header)
    for record in in_vcf:
        gt = list(record.samples[tumour_sample]['GT'])
        if 'SOMATIC' in record.info:
            for allele in set(gt):
                if allele != gt[0]:
                    record.samples[tumour_sample]['GT'] = gt[0], allele
                    out_vcf.write(record)
        elif not somatics_only:
            record.samples[tumour_sample]['GT'] = gt[0], gt[1]
            out_vcf.write(record)
    out_vcf.close()
    try_index(out_vcf_name)

def main(args):
    prepare_octopus_vcf_for_rtg(args['in'], args['out'], args['sample'], args['somatics_only'])

if __name__ == '__main__':
    parser = argparse.ArgumentParser()
    parser.add_argument("in", help="Input VCF file")
    parser.add_argument("out", help="Ouput VCF file")
    parser.add_argument("--sample", help="Tumour sample name")
    parser.add_argument("--somatics_only", help="Only output SOMATIC calls", default=False, action='store_true')
    args = vars(parser.parse_args())
    main(args)
```
</details>

We run this script on our calls:

```shell
$ ./octopus_to_rtg.py \
    vcf/octopus.N0261-sort-cumi.vcf.gz \
    vcf/octopus.N0261-sort-cumi.rtg.somatic.vcf.gz \
    --somatics_only
```

It is important to be aware that we loose information in this process, and sites where a non-reference germline allele overlap a somatic mutation will be incorrectly classified. We also need to format the reference for use with RTG Tools:

```shell
$ rtg format -o reference/hs37d5_sdf reference/hs37d5.fa
```

Finally we evaluate our calls with `vcfeval`:

```shell
$ rtg vcfeval \
    -t reference/hs37d5_sdf \
    -b vcf/N0261.b37.truth.vcf.gz \
    -c vcf/octopus.N0261-sort-cumi.rtg.somatic.vcf.gz \
    -o eval/octopus.N0261-sort-cumi.rtg.somatic.eval \
    --ref-overlap
```

Which reports the following results:

```shell
Threshold  True-pos-baseline  True-pos-call  False-pos  False-neg  Precision  Sensitivity  F-measure
----------------------------------------------------------------------------------------------------
  414.000                170            170         53        104     0.7623       0.6204     0.6841
     None                176            176         72         98     0.7097       0.6423     0.6743
``` 