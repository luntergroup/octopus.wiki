Octopus provides a powerful way to classify variant calls with random forests using the [Ranger](https://github.com/imbs-hl/ranger) random forest library. Pre-trained random forests are available on [Google Cloud](https://console.cloud.google.com/storage/browser/luntergroup/octopus/forests/?project=parabolic-eon-208710). Currently there are forests for germline and somatic variants. You can easily obtain the forests using the Python install script:

```shell
$ ./scripts/install.py --download
```

will download the forests into `octopus/resources/forests/`. The provided forests are suitable for calling typical diploid germline and cancer data. They *may* work well for other types of samples but this is untested. 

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

The option `--config` accepts a JSON format configuration file that specifies the training data and setup. The format of the config file is:

* `"truths"` is a dictionary of truth sets, the key being some unique label (e.g. `"SAMPLE1.truth"`). The label does **not** need to correspond to the sample name. Each truth set contains a sub dictionary with `"vcf"` and `"bed"` value pairs corresponding to the truth variants and high confidence regions, respectively.
* "examples" is a list of examples to use. Each example is dictionary with the following fields:
    - `"reference"`: the reference fasta file. [**required**]
    - '"reads"': A list of BAM files to use. The list may be omitted if a single BAM is used. [default none]
    - `"truth"`: Either the label of the truth set for single sample calling, or a dictionary of sample-truth pairs, where the key is the sample name (in the BAM file), and the value is one of the keys in `"truths"`. [**required**]
    - `"calling_regions"`: A bed file to use for calling (i.e. sets option `--regions-file`). [default none]
    - `"octopus_config"`: An octopus config file to use (i.e. sets options `--config`). Note that the config file should not set any of `--reference`, `--reads`, `--reads-file`, `--regions`, '--regions-file` as these are set automatically. [default none]
    - `"octopus_vcf"`: An octopus VCF to use. If the `"reads"` key is set then the VCF will be used to generate new annotations using the provided reads, if `"reads"` is not set then it is assumed that the provided VCF is already annotated with all required forest measures. This provides is a quick way to merge training runs without having to recall/reannotate everything. [default none]
    - `"tp_fraction"`: The fraction of true positive calls to use for training. [default 1]
    - `"fp_fraction"`: The fraction of false positive calls to use for training. [default 1]
* `"training"` is a dictionary of forest training setting, there are optional two sub-directories:
    - `"cross_validation_fraction"`: the fraction of calls to use for cross-validation.
    - `"hyperparameters"`: a list of hyperparameters to use for cross-validation. Each hyperparameter set can specify:
        * `"trees"`: the number of trees to use (ranger option `--ntrees`).
        * `"min_node_size"`: minimum size of a node in the tree (ranger option `--targetpartitionsize`).
        * `"maxdepth"`: maximum depth of each tree (ranger option `--maxdepth`).

For example, a minimal example is:

```json
{
    "reference": "/path/to/reference.fa",
    "reads": "/path/to/reads.bam",
    "truth": "GIAB//GRCh38//HG001"
}
```

Here, `"truth"` is set to a special label `"GIAB//GRCh38//HG001"`. The script accepts special labels like this for any of the GIAB truth sets - it will download all the required truth data. A more detailed example is: 

```json
{
    "truths": {
        "SAMPLE1.truth": {
            "vcf": "/path/to/truth/variants/sample1.vcf.gz",
            "bed": "/path/to/truth/variants/sample1.bed"
        },
        "SAMPLE2.truth": {
            "vcf": "/path/to/truth/variants/sample2.vcf.gz",
            "bed": "/path/to/truth/variants/sample2.bed"
        },
    },
    "examples": [
        {
            "reference": "/path/to/reference.fa",
            "reads": "/path/to/reads1.bam",
            "truth": "SAMPLE1.truth"
        },
        {
            "reference": "/path/to/reference.fa",
            "reads": [
                "/path/to/reads1.bam",
                "/path/to/reads2.bam"
            ],
            "truth": {
                "SAMPLE1": "SAMPLE1.truth",
                "SAMPLE2": "SAMPLE2.truth"
            },
            "calling_regions": "/path/to/calling/regions.bed",
            "octopus_config": "/path/to/octopus/config.txt"
        },
        {
            "reference": "/path/to/reference.fa",
            "truth": "SAMPLE2.truth",
            "octopus_vcf": "/path/to/octopus/annotated/calls.vcf.gz"
        },
    ],
    "training": {
        "cross_validation_fraction": 0.2,
        "hyperparameters": [
            {
                "trees": 500,
                "min_node_size": 10
            },
            {
                "trees": 500,
                "min_node_size": 20
            },
            {
                "trees": 500,
                "max_depth": 10
            },
            {
                "trees": 500,
                "max_depth": 20
            },
            {
                "trees": 200,
                "max_depth": 10
            }
        ]
    }
}
```

The default behaviour of the script is to use all calls for training, however if the option `--kind=somatic` is used then only variants called `SOMATIC` are used for training. This can be used to generate somatic forests.