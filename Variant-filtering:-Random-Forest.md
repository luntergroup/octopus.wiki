Octopus provides a powerful way to classify variant calls with random forests using the [Ranger](https://github.com/imbs-hl/ranger) random forest library. Pre-trained random forests are hosted on [Google Cloud](https://console.cloud.google.com/storage/browser/luntergroup/octopus/forests/?project=parabolic-eon-208710). Currently there are forests for germline and somatic variants. You can easily obtain the forests using the Python install script:

```shell
$ ./scripts/install.py --download
```

will download the forests into `octopus/resources/forests/`.

## Using random forest filtering

#### Germline variant random forest filtering

To filter germline variants using the germline random forest, just specify the path to the forest in the `--forest-file` option:

```shell
$ octopus -R hs37d5.fa -I NA12878.bam \
    --forest resources/forests/germline.forest
```

All calls will be annotated with the `FORMAT` field `RFGQ`, which is the phred-scaled probability of the `GT` call being correct according to the forest model. Each record will also be annotated with an `INFO` field, `RFGQ_ALL`, which is the phred-scalled probability that all `GT` calls in the record are correct, this probability is used to filter calls (see [`--min-forest-quality`](https://github.com/luntergroup/octopus/wiki/Command-line-reference#option---min-forest-quality)) with the `RF` filter.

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

The supplied random forest should perform well for the majority of users, however, it is possible that performance can be improved by training a new forest model on your own data.

In addition to Octopus requirements, training new forest models requires the following:

1. A truth set of variants and high-confidence regions (e.g. GIAB, or SynDip).
2. A working copy of [Ranger](https://github.com/imbs-hl/ranger).
3. A working copy of [RTG Tools](https://www.realtimegenomics.com/products/rtg-tools).

Forest models can be (and ideally should be) trained on multiple examples runs (i.e. a run of Octopus). Each example can itself be calls for a single sample, or joint calls for multiple samples. For joint calls, annotations for each sample with truth data (which may be a subset of the jointly called samples), will be used for training.
Training new forests is done using the bundled Python script [train_random_forest.py](https://github.com/luntergroup/octopus/blob/develop/scripts/train_random_forest.py). If the RTG Tools binary `rtg` and the Ranger binary `ranger` are in your path, then the script is invoked like:

```shell
$ train_random_forest.py \
    --config config.json \
    --output /path/to/results \
    --threads 20 \
    --kind germline # [default] or somatic
```

The option `--config` accepts a JSON format configuration file that specifies the training data and setup.
 If `--kind=somatic` then only variants called `SOMATIC` are used for training.