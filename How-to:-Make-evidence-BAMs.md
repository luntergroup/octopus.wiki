Octopus can generate 'evidence' BAMs for single sample calling. To generate a single BAM file containing realigned reads supporting called variants use the `--bamout` option:

```shell
$ octopus -R hs37d5.fa -I NA12878.bam -o octopus.vcf --bamout octopus.bam
```

To generate split BAM files (one for each called haplotype) use the `--bamout` option, but specify only the file prefix:

```shell
$ octopus -R hs37d5.fa -I NA12878.bam -o octopus.vcf --bamout octopus
```

Octopus will generate BAM files (`octopus1.bam`, `octopus2.bam`, ...) for the number of haplotypes in the sample. Note that although each split BAM is haploid, the variants in each are only phased according to the phase sets called in the output VCF.