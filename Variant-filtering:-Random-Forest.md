Octopus provides a powerful way to classify variant calls with random forests using the [ranger](https://github.com/imbs-hl/ranger) random forest library. Pre-trained random forests are hosted on [Google Cloud](https://console.cloud.google.com/storage/browser/luntergroup/octopus/forests/?project=parabolic-eon-208710). Currently there are forests for germline and somatic variants. You can easily obtain the forests using the Python install script:

```shell
$ ./scripts/install.py --download
```

Will download the forests into `octopus/resources/forests/`.

#### Germline variant random forest filtering

To filter germline variants using the germline random forest, just specify the path to the forest in the `--forest-file` option:

```shell
$ octopus octopus -R hs37d5.fa -I NA12878.bam \
    --forest resources/forests/germline.forest
```

Calls will be annotated with `INFO` field `RFQUAL`, which is also used to filter calls with the `RF` filter.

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