Octopus provides a powerful way to classify variant calls with random forests using the [Ranger](https://github.com/imbs-hl/ranger) random forest library. Pre-trained random forests are hosted on [Google Cloud](https://console.cloud.google.com/storage/browser/luntergroup/octopus/forests/?project=parabolic-eon-208710). Currently there are forests for germline and somatic variants. You can easily obtain the forests using the Python install script:

```shell
$ ./scripts/install.py --download
```

Will download the forests into `octopus/resources/forests/`.

## Using random forest filtering

#### Germline variant random forest filtering

To filter germline variants using the germline random forest, just specify the path to the forest in the `--forest-file` option:

```shell
$ octopus -R hs37d5.fa -I NA12878.bam \
    --forest resources/forests/germline.forest
```

Calls will be annotated with `FORMAT` field `RFQUAL`, which is also used to filter calls with the `RF` filter.

#### Somatic variant random forest filtering

When calling germline and somatic variants, you need to provide both random forests:

```shell
$ octopus -R hs37d5.fa -I normal.bam tumour.bam -N NORMAL \
    --forest resources/forests/germline.forest \
    --somatic-forest resources/forests/somatic.forest
```
However, if you are calling somatic variants only (i.e. using the `--somatics-only` flag), then you just need to provide the somatic forest:

```shell
$ octopus -R hs37d5.fa -I normal.bam tumour.bam -N NORMAL \
    --somatics-only \
    --somatic-forest resources/forests/somatic.forest
```

#### Re-filtering an Octopus VCF with random forests

Random forest filtering can be applied to a VCF file produced by Octopus without recalling with the `--filter-vcf` option:

```shell
$ octopus -R hs37d5.fa -I NA12878.bam \
    --filter-vcf unfiltered.vcf.gz \
    --forest resources/forests/germline.forest \
    -o filtered.vcf.gz
```

Note this will overwrite any existing filtering information. Note, the VCF file cannot be a `--legacy` VCF file, and should contain all variant calls that Octopus would make by default (i.e. do not use a VCF produced with the `--somatics-only` option).

## Training random forests

Training new random forests currently requires a little bit of work; there are four steps:

1. Call variants with [measure](https://github.com/luntergroup/octopus/wiki/Variant-filtering) annotations.
3. Classify calls into true and false positives.
2. Produce training data from the classified calls.
3. Run Ranger on the training data.

You will also need to have the C++ [Ranger](https://github.com/imbs-hl/ranger) binary installed on your machine.

Octopus expects all random forests to have been trained on a particular list of measures:

```
AC AD AF ARF BQ CC CRF DP FRF GC GQ GQD NC MC MF MP MRC MQ MQ0 MQD PP PPD QD QUAL REFCALL REB RSB RTB SB SD SF SHC SMQ SOMATIC STR_LENGTH STR_PERIOD
```

This is because Ranger does not store input variable names in the trained forest file, so we would either need to create a separate meta information file with this information for each forest, or request the user input the training variables. Although the current solution of "using everything" is not ideal, since some variables will always be missing or not be informative (e.g. `NC` for germline calling), we feel this is the best solution for now.

#### Call variants with annotations

To make an annotated VCF file, we use the `--annotations` option:

```shell
$ octopus -R hs37d5.fa -I NA12878.bam \
    -f off \
    --annotations forest \
    -o octopus.NA12878.annotated.vcf.gz \
    --legacy
```

Note that we used `forest` as the argument to `--annotations` which automatically selects all the random forest annotations. This will add `INFO` and `FORMAT` fields for each measure. We have request a `--legacy` VCF as this will be used to classify calls later.

We can also annotate an existing Octopus VCF file with the `--filter-vcf` option:

```shell
$ octopus octopus -R hs37d5.fa -I NA12878.bam \
    -f off \
    --filter-vcf octopus.NA12878.vcf.gz \
    --annotations $RF_MEASURES \
    -o octopus.NA12878.annotated.vcf.gz \
    --legacy
```

The same command is used to annotate joint calls (e.g. tumour-normal); measures that are sample specific will be reported separately in `INFO` fields (other than `GQ`).

#### Classify annotated calls

Next we need to classify calls into true and false positives. This is the trickiest task, since call comparison is notoriously difficult due to VCF representation issues. We recommend using [RTG Tools vcfeval](https://www.realtimegenomics.com/products/rtg-tools), although it is important to be aware that vcfeval only supports haploid and diploid genotype comparisons, so we will need to manipulate Octopus' VCF output for somatic mutations (see below).

Suppose our truth set is `NA12878.truth.vcf.gz` (e.g. from [Genome in a Bottle](http://jimb.stanford.edu/giab)). We can classify our annotated Octopus calls - `octopus.NA12878.annotated.legacy.vcf.gz` - using vcfeval with the following command:

```shell
$ rtg vcfeval \
    -b NA12878.truth.vcf.gz \
    -t reference-sdf \
    -c octopus.NA12878.annotated.legacy.vcf.gz \
    --ref-overlap \
    --all-records \
    -o octopus.NA12878.annotated.eval
```

Our annotated true positive examples are then in `octopus.NA12878.annotated.eval/tp.vcf.gz` and our false positive examples are in `octopus.NA12878.annotated.eval/fp.vcf.gz`. Note we used the "legacy" Octopus VCF since vcfeval does not support VCF 4.3. For large curated truth sets such as GIAB, there is often an associated "high confidence" set of intervals, if this is the case then this should also be given to vcfeval (`--evaluation-regions` option) to avoid incorrectly classifying true calls.

#### Classifying somatic calls with vcfeval

As mentioned, vcfeval currently only supports haploid and diploid genotype comparisons, but [Octopus reports somatic calls as triploid or higher](https://github.com/luntergroup/octopus/wiki/Calling-models:-Cancer#vcf-output) (assuming diploid germline). So to use vcfeval we need to make Octopus' VCF output diploid. Here's a simple Python script to convert an Octopus VCF with somatic mutations into a format vcfeval can use:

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
    octopus.tumour.annotated.legacy.vcf.gz \
    octopus.tumour.annotated.legacy.rtg.somatics.vcf.gz \
    --somatics_only
```

It is important to be aware that we loose information in this process, and sites where a non-reference germline allele overlap a somatic mutation will be incorrectly classified.

### Make Ranger compatible training data

Next, we extract the measure annotations from the classified calls into a format Ranger accepts (CSV, TSV, or space-separated). Each row in the data file is a training example (i.e. one sample call). File data file must include a single header line containing variable (measure) names, and a final column with the truth status of each row. The name of the truth column is an input to Ranger, I normally use "TP".

It is important to be aware that some measures can be reported as 'missing' by Octopus, and will have a value of `"."`. Ranger does not accept missing data, and all input must be numeric, so we need to set these missing values to a reasonable default. We use ``-1`` for missing values, as most measures should be positive anyway. You should do the same since Octopus will internally use `-1` for missing data for prediction.

The following Python code demonstrates how to convert a classified annotated Octopus VCF file with a single sample to Ranger training data format.

```python
import csv
import numpy as np
from pysam import VariantFile

default_measures = ['AC', 'AD', 'AF', 'ARF', 'BQ', 'CC', 'CRF', 'DP', 'FRF', 'GC', 'GQ', 'GQD', 'NC', 'MC', 'MF', 'MP', 'MRC', 'MQ', 'MQ0', 'MQD', 'PP', 'PPD', 'QD', 'QUAL', 'REFCALL', 'REB', 'RSB', 'RTB', 'SB', 'SD', 'SF', 'SHC', 'SMQ', 'SOMATIC', 'STR_LENGTH', 'STR_PERIOD']

def get_annotation(field, rec):
    if field == 'QUAL':
        return rec.qual
    elif field in rec.format:
        res = rec.samples[list(rec.samples)[0]][field]
        if type(res) == tuple:
            res = res[0]
        return res
    else:
        res = rec.info[field]
        if type(res) == tuple:
            res = res[0]
        return res

def is_missing(x):
    return x == '.' or np.isnan(float(x))

def field_to_string(x, missing_value):
    return str(missing_value) if is_missing(x) else str(x)

def make_ranger_data(octopus_vcf_path, out_path, classifcation, measures=default_measures, missing_value=-1):
    vcf = VariantFile(octopus_vcf_path)
    with open(out_path, 'w') as ranger_data:
        datwriter = csv.writer(ranger_dat, delimiter=' ')
        for rec in vcf:
            row = [field_to_string(get_annotation(measure, rec), missing_value) for measure in measures]
            row.append(str(int(classifcation)))
            datwriter.writerow(row)
```

### Run Ranger on training data

Finally, we need to run Ranger with the training data file. Ranger supports several random forest types, Octopus requires the probability classification variants which is specified with the --probability option. There are various other parameters that control the random forest that can be specified. We have generally found a forest containing 100-500 trees, and a minimum node size of 5-20 works well. Supposing our training data is written to `training_data.dat`, here's an example execution of Ranger:

```shell
$ ranger \
    --file training_data.dat \
    --depvarname TP \
    --probability \
    --write \
    --ntree 300 \
    --targetpartitionsize 20 \
    --nthreads 10 \
    --outprefix germline.wgs \
    --verbose
```

The trained forest that is given to Octopus is written to `germline.wgs.forest`.

### Example Python scripts

There are two bundled Python scripts in the main source tree that can be used for training Ranger random forests:

* [train_random_forest.py](https://github.com/luntergroup/octopus/blob/develop/scripts/train_random_forest.py) is an all-in-one BAM -> forest script for diploid germline training. It assumes all calls are compared with the same truth set. You can use it like:

```shell
./train_random_forest.py \
    -R hs37d5.fa \
    -I NA12878.bam \
    -T "1 to X" \
    --truth NA12878.truth.vcf.gz \
    --confident NA12878.truth.bed \
    --octopus octopus \
    --rtg rtg \
    --sdf hs37d5.sdf \
    --ranger ranger \
    --prefix germline.wgs \
    -o forests \
    --threads 10 
```

* [train_somatic_random_forest.py](https://github.com/luntergroup/octopus/blob/develop/scripts/train_somatic_random_forest.py) expects a set of annotated calls from paired tumour or tumour-only samples. All of the measured used for training must be present in the calls. It can be used like:

```shell
./train_somatic_random_forest.py \
    -V octopus.tumour.annotated.legacy.vcf.gz \
    --truth tumour.truth.vcf.gz \
    -T tumour.truth.bed \
    --octopus octopus \
    --rtg rtg \
    --sdf hs37d5.sdf \
    --ranger ranger \
    --prefix somatic.paired \
    -o forests \
    --threads 10
```



These scripts will not cover all cases and are primarily intended as starting points.