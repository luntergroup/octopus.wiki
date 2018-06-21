Since octopus internally builds and calls haplotypes, it is able to output _phased_ variant calls. Longer haplotypes can result in longer range phasing, and broadly speaking also improve calling accuracy. However, longer haplotypes require more computational effort. By default, octopus builds long enough haplotypes that result in high calling accuracy whilst keeping runtimes reasonable. This means octopus does not always report the longest haplotypes it could do. There are essentially two parameters that control maximum haplotype length:

* `--max-haplotypes` (`-x`): The maximum number of haplotypes that can be considered by the genotype model.
* `--phasing-level` (`-l`): How aggressively octopus should try to phase variants.

For example, to phase variants in the HLA of a single individual:

```shell
$ octopus -R hs37d5.fa -I NA12878.bam -t hla-regions.bed -l aggressive -x 500
```